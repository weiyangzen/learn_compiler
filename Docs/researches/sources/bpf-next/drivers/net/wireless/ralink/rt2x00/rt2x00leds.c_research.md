# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00leds.c

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00leds.c`
- Purpose: generic LED registration and runtime control for radio, association, activity, and signal-quality indications.
- Important symbols: `rt2x00leds_led_quality`, `rt2x00led_led_activity`, `rt2x00leds_led_assoc`, `rt2x00leds_led_radio`, register/unregister/suspend/resume helpers.
- Dependencies: LED classdev API, `struct rt2x00_led`, and core driver state including RSSI offset and wiphy naming.
- Integration role: optional peripheral layer registered by the generic device core; backend drivers populate LED callbacks/types elsewhere.
- Risks: quality LED brightness calculation depends on positive RSSI after applying `rssi_offset`; incorrect offset skews indication. Suspend/unregister paths must avoid touching inaccessible hardware, reflected in the guarded logic.
- Study notes: LED names are derived from `driver-phy::role`, and throughput-trigger blink defaults are set elsewhere in device probe.
