# Research: sources/bpf-next/drivers/leds/leds-ipaq-micro.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-ipaq-micro.c`
Purpose: notification LED driver layered on the iPAQ microcontroller messaging interface. Important symbols are `micro_leds_brightness_set()` and `micro_leds_blink_set()`, which build `MSG_NOTIFY_LED` payloads encoding on/off and decisecond duty timings for the green LED. Dependencies are the parent `ipaq_micro` MFD device and synchronous message transmission. Integration role: exposes one LED with both brightness and blink operations; risks are protocol quirks documented in comments, green-only behavior despite defined yellow constants, and a static global `led_classdev` instance.
