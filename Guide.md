# Prerequisites
* Working VFIO setup with looking-glass
* VRR capable monitor
* Support for VRR on host (plasma 5.27 on Wayland, Gnome 46 on Wayland)
* **HDMI** headless dummy plug with 24c02 EEPROM
* Dremel
* CH341A Programmer with a clamp

# The problem
For VRR to work through the looking-glass, we need each frame to be transferred to host as soon as it is rendered in the VM. Unfortunately, unless the app that we are running is using exclusive fullscreen, Windows's DWM will force v-sync and limit our capture rate to the refresh rate of the connected monitor. This is fine if we set the same refresh rate on client and host and disable VRR on host (the video will be as smooth as possible for a non-vrr display). With variable refresh rate set on host however, the frame pacing will be limited to the VM's refresh rate, but the host will try to set lower refresh rate due to lower FPS, making the video stutter due to poor frame pacising.
On top of that, the looking-glass will try to keep some minimum FPS value and insert repeated frames to achieve this. You can see this behaviour in low FPS scenarios, when FPS is being higher than UPS.

# The solution
The current working solution is to enable VRR inside the VM, limit FPS to the refresh rate of the monitor and set fpsMin in looking-glass settings to 1 (minimum possible value). Additionally, if the game you play does not render mouse cursor, you can set mouseRedraw to true. With mouseRedraw you can see the mouse cursor in high FPS, but moving the mouse will force the monitor to max refresh rate and disable VRR temporarily. This is good if you are playing games where mouse is only visible to operate menus. For strategy, hack and slash etc, where mouse movement is inthegral part of the gameplay, you usually want to set it to off.

# Customizing HDMI Dummy plug
First, it's easier than it seems.
If you buy a HDMI dummy plug from amazon, ebay or any other retailer, you'll notice, that all of them only support 4k at 60 Hz, no VRR, no HDR and no ultrawide resolutions. You can however customise that dummy plug and easily add support to any of these features. It is easier than it look.

### Cut it open
First thing you want to do is to cut it open to access the EEPROM. The dummy plug is basically this, an EEPROM and a few resistors. Use your dremel to cut one side of the metal case. At this point you will be able to pry it open.
If you don't have a dremel, you can cut it with metal saw or even sand down one side with a sandpaper.
Once you open it, put the clamp from your CH341A programmer on the eeprom die (there is a circle mark on the die near the pin 1, make sure that the red wire goes to the pin 1, you might need to use magnifier glass to spot it).

### Software
To edit EEPROM, you'll need 2 pieces of software.
* https://github.com/bigbigmdm/QT-CH341A-LINUX-PROGRAMMER
* AW EDID Editor for Windows (https://www.analogway.com/apac/products/software-tools/aw-edid-editor/)
The AW EDID Editor works fine on Wine or in the VM, so it's up to you how do you want to run it.
First clone the CH341A linux programmer repo and compile it. You need to run it as sudo to access the USB device.

### Modifying EDID
Connect the programmer to the USB port. You should see only one LED to turn on. If both of them turn on, quickly disconnect it, otherwise your hardware might be damaged. Make sure you connected the clamp properly, if it's upside down both LEDs will turn on.
Once it's connected and one LED is turned ON, you can read the data that is saved on the EEPROM. Run CH341A linux programmer software `sudo prog24` and click read. Save it as .bin file.
Now open it with AW EDID Editor. You can also download my file from this repo as a base, as it already has most of the edits done to enable VRR, HDR and add ultrawide resolution.
When you finish editing, save the file (use different name so you always keep your original file untouched). You can now open the new file in prog24 app and write it to the EEPROM.

### Setting up Windows
First, go to nvidia control panel, G-SYNC tab and enable G-SYNC compatible mode for both fullscreen apps and windowed apps.
Now go to 3 application settings tab and select ... to G-Sync. You can also set FPS cap for both fullscreen and windowed apps - set it to your actual monitor's refresh rate.


