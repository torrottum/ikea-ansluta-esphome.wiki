1. Add the `spi` and `ikea_ansluta` components. For example (for the pins, you need to know the SPI pins for your esp):
    ```yaml
      spi:
        clk_pin: GPIO14
        miso_pin: GPIO12
        mosi_pin: GPIO13

      ikea_ansluta:
        cs_pin: GPIO15
    ```
1. Note the name and entity id and remote address for the old MQTT light in Home Assistant
1. Set the name in your esphome configuration. For example, if your name was `Ansluta Light` and the remote address was `0x35c0`:
    ```yaml
    light:
      - platform: ikea_ansluta
        name: 'IKEA Ansluta '
        remote_address: 0x35c0
    ```
1. Remove the MQTT light config from Home Assistant
1. Upload your configuration to your esp
1. If you need to, change the entity id of the light to the old id in the Home Assistant UI.