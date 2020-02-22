Welcome to the homebridge_yeelight wiki!

This is a simple Todo list:
- Add config handling
- Add config entry for deactivating Wifi Bulbs
- Recognize capabilities of bulbs not based on model, but based on support response from broadcast.
- Add correct Homekit characteristics (not only temperature, but also color to bedside lamp)
- Add possibility to ignore bulbs in the config
- Add automatic reconnect to BLE devices
- Add silent mode to log just the important messages (no "start scan", "stop scan" messages)

Fixes:
- Fix shutdown of homebridge, if this plugin is active.
- Fix automatic startup of homebridge after restart of Raspberry Pi.