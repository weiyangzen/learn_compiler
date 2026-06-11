# Research: sources/bpf-next/drivers/leds/leds.h

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds.h`
Purpose: internal LED core header for drivers within this directory.

Important symbols/configuration: exposes `led_get_brightness()` inline, software blink/brightness helper prototypes, trigger read/write entry points, and the global LED list plus `leds_list_lock`.

Dependencies/integration: private core-driver interface layered on top of `<linux/leds.h>`.

Risks/study notes: `led_get_brightness()` returns the cached `led_cdev->brightness` field only; it is not a hardware readback.
