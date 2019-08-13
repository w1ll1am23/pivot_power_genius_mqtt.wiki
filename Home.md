Welcome to the pivot_power_genius_mqtt wiki!

# WARNING: Risk of electrocution! Make sure you are have the Pivot Power Genius disconnected from power at all times while disassembling and wiring up the esp8266. 

## The following tools will be required.

- 2.3mm Triangle Head screw driver. I bought these (https://www.amazon.com/dp/B01GYSW84C/ref=cm_sw_em_r_mt_dp_U_3DvnCbZBRZZWD)
- Phillips head screwdriver
- Snips or Soldering iron to remove the Electric Imp
- Soldering iron to install the esp8266

## Tare down the device

There are 10 triangle head screws along the bottom of the device that will need removed.

![Step 1](https://github.com/w1ll1am23/pivot_power_genius_mqtt/blob/master/photos/step_1.jpg)

After removing those screws there are three internal phillips head screws that are different sizes that will need remove.

![Step 2](https://github.com/w1ll1am23/pivot_power_genius_mqtt/blob/master/photos/step_2.jpg)
![Step 3](https://github.com/w1ll1am23/pivot_power_genius_mqtt/blob/master/photos/step_3.jpg)

You can now access the underside of the logic board. It has two phillips head screws holding it in place that will need removed.

![Step 4](https://github.com/w1ll1am23/pivot_power_genius_mqtt/blob/master/photos/under_side.jpg)

Once removed you can pull out the logic board rotate it, and access the Electric Imp that is on top.

![Step 5](https://github.com/w1ll1am23/pivot_power_genius_mqtt/blob/master/photos/top_of_electric_imp.jpg)

The left side of the Electric Imp, the bottom of the photo above has a row of pins that will allow us power an esp8266, control the relays, and utilize the buttons!

The pins are as follows from top to bottom (left to right in the image)

```
1 -> Vcc (3.3v)
2 -> Button 1 input (default HIGH)
3 -> Button 2 input (default HIGH)
4 -> Relay 2 (LOW is off HIGH is on)
5 -> Relay 1 (LOW is off HIGH is on)
6 -> Gnd
```

![Left side of Electric Imp](https://github.com/w1ll1am23/pivot_power_genius_mqtt/blob/master/photos/left_of_electric_imp.jpg)

All of these pins need to be cut or unsoldered from the Electric Imp in order to remove it and make remove for an esp8266.

There are 2 additional pins on the right side of the Electric Imp as seen in the picture below. Not sure what they do, be we don't need them. They will also need cut/unsoldered in order to remove the Electric Imp.
![Right of Electric Imp](https://github.com/w1ll1am23/pivot_power_genius_mqtt/blob/master/photos/right_of_electric_imp.jpg)

Now the Electric Imp is removed.
![Electric Imp removed](https://github.com/w1ll1am23/pivot_power_genius_mqtt/blob/master/photos/electirc_imp_removed.jpg)

## Wire up the esp8266

 I am using an Adafruit Huzzah mostly because it is what I had. I have ordered smaller D1 esp8266s to use for my other Pivot Power Geniuses.

First you need to solder wires to the 6 pins on the left of the board. I used old IDE drive cable wires. I recommend cutting them to about 3 inches so you have some cable to work with. 

* You could probably use jumper wires to connect the esp8266 and the pins on the logic board, but it may be hard to make it all fix in the available space.

![Wires soldered](https://github.com/w1ll1am23/pivot_power_genius_mqtt/blob/master/photos/solder_wires_to_pins.jpg)

Once soldered you should probably heat shrink or electrical tape the connections to prevent shorts.

![Heat shrinked connections](https://github.com/w1ll1am23/pivot_power_genius_mqtt/blob/master/photos/heat_shrink_pins.jpg)

From this point on it is up to you to best position/cut/solder the cables in a way that best works for your eps8266. You can see my wiring in the photos below.

![Left side of esp](https://github.com/w1ll1am23/pivot_power_genius_mqtt/blob/master/photos/left_side_with_esp8266.jpg)

![Right side of esp](https://github.com/w1ll1am23/pivot_power_genius_mqtt/blob/master/photos/right_side_with_esp8266.jpg)

I believe that the Adafruit board I am using has a voltage regulator between the V+ and the esp so I connected the Vcc from the Pivot Power Genius board directly to the esp8266 Vcc, not the breakout board. The Arduino sketch has the pins defined as follows.

```
1 -> Vcc -> Vcc on the esp8266
2 -> Button 1 -> Pin #12 on the esp8266
3 -> Button 2 -> Pin #13 on the esp8266
4 -> Relay 2 -> Pin #5 on the esp8266
5 -> Relay 1 -> Pin #4 on the esp8266
6 -> Gnd -> Ground on the esp8266
```

**Note, do not connect the usb to serial ftdi device to the esp8266 while it is being powered by the Pivot Power Genius. 

If you haven't done so at this point load the sketch https://github.com/w1ll1am23/pivot_power_genius_mqtt/blob/master/pivot_power_genius_mqtt.ino to the esp8266 before closing the Pivot Power Genius back up.