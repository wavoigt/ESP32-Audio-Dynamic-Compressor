# ESP32 Audio Dynamic Compressor / Limiter
<b>mit digitalem Ein- und Ausgang und Analogausgang, optional mit analogem Eingang,<br>
Web Interface über WiFi und IR Remote zur Steuerung, Programmierung über USB.

with digital input and output and analogue output, optionally with analogue input, <br>
Web interface via WiFi and IR Remote for control, and programming via USB. English -> scroll down</b>

Ich verwende diese Schaltung zwischen TV und Soundsystem, um die zum Teil sehr hohe Dynamik von Spielfilmen einzuschränken.<br>
Diese Anleitung ist nicht für Anfänger gedacht.<br> Grundlegende Kenntnisse in Programmierung mit der Arduino IDE setze ich voraus.

<img width="562" height="392" alt="Compr_von_oben" src="https://github.com/user-attachments/assets/46233b0e-0c26-4625-a222-e9f0eeea275c" />

Web Interface<br>
![WebInterface](https://github.com/user-attachments/assets/570b3652-e841-4fad-b4c8-41f3cf9e4280)

<b>Hardware:</b>

ESP32 Wrover Board mit PCM5100A 32bit Stereo DAC 'HiFi-ESP32' https://github.com/sonocotta/esp32-audio-dock<br>
Das Board passt genau in ein Raspberry Pi Gehäuse.<br>
Alternativ kann jedes ESP32 Wrover Board mit 4Mb Flash und 4Mb PSRam verwendet werden (ohne DAC)<br>
ToslinkBee SPDIF zu I2S Converter:<br> 
https://www.audiophonics.fr/en/interface-modules/tinysine-toslinkbee-interface-module-spdif-optical-to-i2s-dir9001-cs8421-24bit-96khz-p-18397.html<br>
Optical Toslink Output Socket on PCB<br>
https://www.audiophonics.fr/en/optical-toslink-plugs/optical-toslink-output-socket-on-pcb-p-17103.html<br>
IR Empfänger TSOP4838 o.ä.<br>
Optionaler ADC: PCM1802 Stereo-A/D-Wandler

<b>Verdrahtung:</b>
	
<table>
  <tr>
    <th></th>
    <th>I2S DATA (Label)</th>
    <th>I2S CLK (Label)</th>
    <th>I2S WS (Label)</th>
    <th>V+</th>
    <th>GND</th>
</tr>
  <tr>
    <td>PCM5100A (onboard)</td>
    <td>GPIO22</td>
    <td>GPIO26</td>
    <td>GPIO25</td>
    <td>3V3</td>
    <td>GND</td>
  </tr>
  <tr>
    <td>TOSLINKBEE</td>
    <td>GPIO19 (MISO)</td>
    <td>GPIO18 (CLK)</td>
    <td>GPIO14 (RST)</td>
    <td>5V</td>
    <td>GND</td>
  </tr>
  <tr>
    <td>TOSLINK OUT</td>
    <td>GPIO23 (MOSI)</td>
    <td></td>
    <td></td>
    <td>5V</td>
    <td>GND</td>
  </tr>
  <tr>
    <td>LED GREEN</td>
    <td>GPIO12</td>
    <td></td>
    <td></td>
    <td>5V</td>
    <td>GND</td>
  </tr>
  <tr>
    <td>LED RED</td>
    <td>GPIO21</td>
    <td></td>
    <td></td>
    <td>5V</td>
    <td>GND</td>
  </tr>
  <tr>
    <td>IR RECEIVER</td>
    <td>GPIO39 (IR_IN)</td>
    <td></td>
    <td></td>
    <td>3V3</td>
    <td>GND</td>
  </tr>
</table>


<b>Software:</b>

Die Software ist für die Arduino IDE gedacht.<br>
- Compressor6.ino<br>
- Audio Library https://github.com/pschatzmann/arduino-audio-tools Release 1.1.0 of March 2025, you find it under "Releases" Tab
  (not tested with newer Releases! thx to pschatzmann for his great audio processing library)<br>
- TinyHttp Library https://github.com/pschatzmann/TinyHttp Release 1.0<br>
- Arduino IRremote https://github.com/Arduino-IRremote/Arduino-IRremote<br>

<b>Anleitung:</b>

Leider ist der Dynamic Compressor in der arduino-audio-tools library nur für mono Betrieb ausgelegt.<br>
Für Stereo Betrieb musste ich die files AudioEffects.h and AudioEffect.h modifizieren.<br>
Kopiere die files AudioEffects.h and AudioEffect.h in den Arduino library folder:<br>Arduino\libraries\audio-tools\src\AudioTools\CoreAudio\AudioEffects<br>
Falls du die Original files verwenden möchtest, musst du die Zeilen mit 'Compressor_Stereo' und 'Compressor_Active' in der Compressor6.ino auskommentieren. 
Der Compressor arbeitet dann im mono Betrieb<br>
Mit der IR Remote kann nur der Threshold eingestellt werden.<br>
Die IR Remote muss in IR_Remote.h konfiguriert werden.<br>
Alles weitere siehe Compressor6.ino

Der Compressor in der Original Library (AudioEffect.h) tut was er soll, aber bei hohen Kompressionsraten neigt er leider zur 'Überkompression', d.h bei lauten Passagen wird das Signal zu stark zurückgeregelt. <br>
Ich habe ihn vollständig ersetzt durch einen Limiter, der sehr zufriedenstellend arbeitet<br>
Dabei habe ich aufgrund der begrenzten Prozessorleistung des ESP32 auf nichtlineare Berechnungen verzichtet, wie exp(), log() etc.<br>
Ideen und Verbesserungsvorschläge sind willkommen :-)

# English:

I use this circuit between TV and sound system to limit the high dynamics of feature films. <br>
These instructions are not intended for beginners. <br>
Basic knowledge of programming with the Arduino IDE is required. <br>

Unfortunately, the Dynamic Compressor in the arduino-audio-tools library is only designed for mono operation. <br>
For stereo operation I had to modify the files AudioEffects.h and AudioEffect.h. <br>
Copy the files AudioEffects.h and AudioEffect.h into the Arduino library folder: <br>
Arduino\libraries\audio-tools\src\AudioTools\CoreAudio\AudioEffects <br>
If you want to use the original files, you must comment out the lines with ‘Compressor_Stereo’ and ‘Compressor_Active’ in Compressor6.ino. <br>
The compressor then works in mono mode. <br>
With IR Remote you can change only the threshold.<br>
The IR Remote has to be configered in IR_Remote.h.<br>
For everything else, see Compressor6.ino <br>

The compressor in the original library (AudioEffect.h) does what it should, but at high compression rates it unfortunately tends to ‘overcompress’, i.e. the signal is reduced too much in loud passages. <br>
I replaced it completely with a limiter, which works very satisfactorily<br>
Due to the limited processing power of the ESP32, I have dispensed with non-linear calculations such as exp(), log() etc.<br>
Ideas and suggestions for improvement are welcome :-)

Translated with DeepL.com (free version)
