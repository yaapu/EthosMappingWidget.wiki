## CRSF and ELRS support

Starting with Ethos 1.4.1 the widget also supports CRSF and ELRS. While using Crossfire, ELRS or other lua configuration scripts the widget [needs to be paused](#how-to-pause-the-widget)

## Expose telemetry as Ethos sources

Starting with version 1.0.0 beta1 the Widget can expose telemetry as LUA Sources, check the docs [here](https://github.com/yaapu/FrskyTelemetryScript/wiki/Ethos:-exporting-ArduPilot-sensors-as-LUA-Sources)

# Installation steps

Copy the contents of the [ETHOS/ALL/SD](https://github.com/yaapu/FrskyTelemetryScript/tree/dev/ETHOS/ALL/SD) folder to the root of your radio SD Card.

Next copy the radio specific files to your SD card:
- For X20 radios copy [ETHOS/X20/SD folder](https://github.com/yaapu/FrskyTelemetryScript/tree/dev/ETHOS/X20/SD)
- For X10 and X12 radios copy [ETHOS/X10_X12/SD folder](https://github.com/yaapu/FrskyTelemetryScript/tree/dev/ETHOS/X10_X12/SD)
- For X18 radios copy [ETHOS/X12/SD folder](https://github.com/yaapu/FrskyTelemetryScript/tree/dev/ETHOS/X18/SD)

![image](https://user-images.githubusercontent.com/30294218/194694455-d963e5d9-24c6-4daa-a6d2-f19a18cb69e0.png)

Now you need to add a new Full Screen telemetry widget

Press DISP or the [plus] button

![image](https://user-images.githubusercontent.com/30294218/194424030-f509ef1e-5c22-414e-8fff-2a4b6402fa07.png)

Add a new screen

![image](https://user-images.githubusercontent.com/30294218/194424465-47e076eb-a0f5-44b6-8cda-b2dfb33d8bc0.png)

Select the full screen layout

![image](https://user-images.githubusercontent.com/30294218/194424591-8627428b-d804-4efb-a32b-bb3f810d50b4.png)

Now select the Yaapu Telemetry widget

![image](https://user-images.githubusercontent.com/30294218/194424709-62017b08-e9c3-440c-bb35-bf6b78d24701.png)

![image](https://user-images.githubusercontent.com/30294218/194424750-36c58b3f-e41c-4654-9543-76dddc81376f.png)

Configure the widget

![image](https://user-images.githubusercontent.com/30294218/194424877-09f14df7-5296-4f68-8326-2134cf4a2121.png)

Disable the title bar

![image](https://user-images.githubusercontent.com/30294218/194424951-ebc09ab1-6cf5-4f0d-866a-68d2ce0d0e06.png)

Select a link quality source

![image](https://user-images.githubusercontent.com/30294218/194425199-da267d98-d723-4237-8d06-fbdcfef64b08.png)

![image](https://user-images.githubusercontent.com/30294218/194425268-744c5445-9aa1-4883-820a-be548f641884.png)

Optional: make the Yaapu Widget the default one

![image](https://user-images.githubusercontent.com/30294218/194425464-0313531d-aa3d-4031-b837-811bae5e4d2c.png)

![image](https://user-images.githubusercontent.com/30294218/194425574-10e97b27-c634-4404-8eba-7f23f7e9b0c5.png)

press [RTN] to go back to the main view

![image](https://user-images.githubusercontent.com/30294218/194425740-319abd9c-3b46-4771-ae12-e6d870c0d712.png)

## Maps setup

To setup the MAPS view do the same procedure to add anoher widget screen, after adding it enter the widget configuration and change the default view

![image](https://user-images.githubusercontent.com/30294218/194425973-eaf33211-eead-4004-9bb2-adcf37986896.png)

You can switch between screens with the scroll wheel, by touch gestures or pressing the page button

![image](https://user-images.githubusercontent.com/30294218/194426198-0da81efa-1022-4f0f-b3de-8cbe3526f744.png)

### Zoom control

Activate the widget context menu by touching the screen or by pressing the wheel button nad select Zoom In/Out

**Note:** On touch enabled devices zoom can be controlled by touching the right top/bottom half of the screen

![image](https://user-images.githubusercontent.com/30294218/197723575-7260734d-87e9-43f9-a12d-dfe5d29f991d.png)


## Message display

On X20 and X18 radios one can enter the full screen message history by touching the botton status text messages list.

On X10/X12 radios one needs to create a new widget page and select "messages" as screen type.

### How to pause the widget

In order to use external LUA protocol configuration scripts the widget needs to be paused.

Pausing will allow external scripts to have exclusive access to the telemetry feed,

Activate the widget context menu by touching the top half of the screen or by pressing the wheel button

![image](https://user-images.githubusercontent.com/30294218/197415590-bb089c3e-0ff1-496d-9701-9551943d8733.png)

select the pause widget option to stop the widget from processing telemetry data

![image](https://user-images.githubusercontent.com/30294218/197415613-516bf325-157c-4980-ae6c-a5952e09e926.png)

with the widget paused external LUA scripts have exclusive access to the telemetry feed.

To get the widget back to normal simply access the context menu again

![image](https://user-images.githubusercontent.com/30294218/197415717-7070c872-468d-4fc8-b7f0-068211934a38.png)


### Using ArduPilot telemetry as sources on Ethos

please follow this [procedure](https://github.com/yaapu/FrskyTelemetryScript/wiki/Ethos:-exporting-ArduPilot-sensors-as-LUA-Sources)




