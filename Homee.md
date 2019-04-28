<h1>Welcome to the wmbusmeters wiki!</h1>

This page contains information how to add readings from wmbusmeters
output to different home automation software.

<h2>"Domoticz":https://www.domoticz.com/</h2>

<h2>"Home Assistant":https://www.home-assistant.io/</h2>

Add MQTT configuration to config file /etc/wmbusmeters.conf

<pre><code>shell=/usr/bin/mosquitto_pub -h localhost -t wmbusmeters/"$METER_ID" -m "$METER_JSON"</code></pre>

Add sensor configuration to Home Assistant configuration file (as example for water meter readings)

<pre><code>  - platform: mqtt
    name: "meter_name"
    state_topic: "wmbusmeters/12345678"
    value_template: '{{ value_json["total_m3"] }}'
    unit_of_measurement: "m3"
</code></pre>


<h2>"ioBroker":http://www.iobroker.net/</h2>
