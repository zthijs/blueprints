# Blueprints

A collection of Home Assistant blueprints.

---

## AWTRIX

Blueprints for the [AWTRIX 3](https://blueforcer.github.io/awtrix3/) pixel display.

---

### Media Player

Displays the currently playing song title and artist from any Home Assistant media player entity.

![Media Player](assets/images/mediaplayer.gif)

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fzthijs%2Fblueprints%2Frefs%2Fheads%2Fmain%2Fawtrix%2Fmediaplayer.yaml)

**File:** `awtrix/mediaplayer.yaml`

Configure the media player entity, icon, text color, and whether to show it as a custom app or notification. The display clears automatically when playback stops.

---

### HomeWizard P1 Meter

Displays the current active power usage (W) from a HomeWizard P1 meter.

![HomeWizard P1 Meter](assets/images/homewizard.gif)

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fzthijs%2Fblueprints%2Frefs%2Fheads%2Fmain%2Fawtrix%2Fhomewizard.yaml)

**File:** `awtrix/homewizard.yaml`

Updates whenever the power sensor changes state. Supports both custom app and notification mode.

---

### Generic Sensor

Displays any sensor value on the AWTRIX display with a configurable icon and unit.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fzthijs%2Fblueprints%2Frefs%2Fheads%2Fmain%2Fawtrix%2Fsensor.yaml)

**File:** `awtrix/sensor.yaml`

Pick any sensor entity, set a unit suffix, icon, text case, repeat count, and background/text colors. Updates on every state change.

---

### ENTSO-e Electricity Price

Displays the current electricity market price with a color-coded hourly price bar along the bottom of the display, so you can see at a glance when energy is cheapest.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fzthijs%2Fblueprints%2Frefs%2Fheads%2Fmain%2Fawtrix%2Fentso-e.yaml)

**File:** `awtrix/entso-e.yaml`

Requires the [ENTSO-e Transparency Platform](https://www.home-assistant.io/integrations/entsoe/) integration. Uses `sensor.current_electricity_market_price` for the live price and `sensor.average_electricity_price` (with its `prices_today` attribute) for the 24-hour bar. Colors are interpolated across a configurable price map (default: green → yellow → orange → red).

---

### Required Icons

Install the following icons on your AWTRIX device via the icon manager before using the blueprints.

#### PM2.5 Air Quality (hardcoded)

| ID | Used when |
|----|-----------|
| `606` | Air quality is good (below warning threshold) |
| `10940` | Air quality is at warning level |
| `605` | Air quality is at danger level |

#### HomeWizard P1 Meter (default, configurable)

| ID | Description |
|----|-------------|
| `8644` | Active power icon |

#### Media Player (default, configurable)

| ID | Description |
|----|-------------|
| `647` | Music / media icon |

#### ENTSO-e Electricity Price (default, configurable)

| ID | Description |
|----|-------------|
| `8644` | Energy / lightning icon |

---

## Presence

---

### Motion Light with Evening Dimming

Turns lights on with motion and off again when nobody is there. The lights dim slowly in the evening and brighten again in the morning, and can optionally be taken over by hand.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fzthijs%2Fblueprints%2Frefs%2Fheads%2Fmain%2Fpresence%2Fadaptive.yaml)

**File:** `presence/adaptive.yaml`

Requires Home Assistant 2026.8 or newer. Pick a motion, occupancy or presence sensor, the lights, how long to wait before turning them off (default: 5 minutes), an evening dimming sensor, and the day and evening brightness (default: 100% and 40%).

**Evening dimming sensor:** a sensor that goes from `0` (day brightness) to `100` (evening brightness). All rooms can share one sensor and still use their own brightness levels. This example for `configuration.yaml` dims between 20:00 and 23:00 and brightens between 06:00 and 08:00:

```yaml
template:
  - sensor:
      - name: Evening dimming
        unique_id: evening_dimming
        unit_of_measurement: "%"
        state: >
          {% set hour = now().hour + now().minute / 60 %}
          {% if hour >= 23 or hour < 6 %}
            100
          {% elif hour >= 20 %}
            {{ ((hour - 20) / 3 * 100) | round(0) | int }}
          {% elif hour < 8 %}
            {{ ((8 - hour) / 2 * 100) | round(0) | int }}
          {% else %}
            0
          {% endif %}
```

**Manual control (optional):** create an input boolean for each room and select it as the manual mode helper. Using the wall switch, or changing the lights from Home Assistant, then pauses motion and dimming. The lights turn off and automatic mode returns once the room has been empty for a while (default: 15 minutes). Restarting Home Assistant also ends manual mode.

- **Wall switch:** select the switch's Action event entity. Each `press` event turns the lights off if they are on, or on at day brightness if they are off. For a switch with two buttons, you can choose left or right.
- **Extra lights to watch:** if you control a light group, add its members here so that changing one of them also starts manual mode.

If the motion sensor is bound directly to the lights over Zigbee, remove that binding when using manual control. Otherwise the sensor keeps turning the lights back on.

---

## ENTSO-e

Blueprints that use [ENTSO-e Transparency Platform](https://www.home-assistant.io/integrations/entsoe/) electricity price data.

---

### Cheapest Hours Switch

Automatically turns a socket or switch on during the cheapest X hours within a configurable daily time window. Re-evaluates every hour so the socket is always on during the lowest-priced slots.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fzthijs%2Fblueprints%2Frefs%2Fheads%2Fmain%2Fentso-e%2Fcheapest.yaml)

**File:** `entso-e/cheapest.yaml`

Set a time window (same-day or overnight), choose how many hours to run, and the blueprint does the rest. Combines `prices_today` and `prices_tomorrow` so overnight windows work correctly. Example uses: scooter charger (22:00–07:00, 3 hours), dishwasher (21:00–06:00, 2 hours), hot water boiler (00:00–06:00, 4 hours).

---

## Switches

---

### Hue Wall Switch Module

Runs your own actions from a Philips Hue Wall Switch Module connected through Zigbee2MQTT. Supports all four device modes: single/dual rocker and single/dual push button.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fzthijs%2Fblueprints%2Frefs%2Fheads%2Fmain%2Fswitches%2Fhue_wall_switch.yaml)

**File:** `switches/hue_wall_switch.yaml`

Requires Home Assistant 2026.8 or newer and Zigbee2MQTT's experimental event entities (`homeassistant: experimental_event_entities: true`). Pick the module and the device mode set in Zigbee2MQTT, then assign actions per switch: flip for rocker modes, or short press, long press, and release after long press for push-button modes. Update the automation if you change the mode in Zigbee2MQTT later.

---

### Schedule-Synced Switches

Keeps one or more switches in sync with a schedule or calendar, and restores the scheduled state after a manual override, a Home Assistant restart, or when a switch comes back online.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fzthijs%2Fblueprints%2Frefs%2Fheads%2Fmain%2Fswitches%2Fschedule_sync.yaml)

**File:** `switches/schedule_sync.yaml`

Requires Home Assistant 2024.10 or newer. Pick a schedule or calendar, the switches that should follow it, and how long a manual change is kept (default: 2 hours). The start or end of a schedule block ends a manual override immediately.

**Pausing (optional):** select an input boolean, such as vacation mode, to pause the schedule while it is on. You can have the switches turned off (default) or left as they are. When it is turned off again, the switches return to the schedule immediately.

---

## Notifications

---

### Appliance Done

Sends a notification to your phone(s) when an appliance finishes its cycle, detected via a power sensor. Useful for dishwashers, washing machines, scooter chargers, and similar devices.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fzthijs%2Fblueprints%2Frefs%2Fheads%2Fmain%2Fnotifications%2Fappliance.yaml)

**File:** `notifications/appliance.yaml`

Set a start power threshold (to detect when the cycle begins) and an end threshold (to detect when it finishes). A configurable dead zone prevents false end triggers right after startup. Create one automation per appliance with its own sensor, thresholds, and message.
