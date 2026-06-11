# Research: sources/bpf-next/drivers/leds/leds-sunfire.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-sunfire.c`
Purpose: Sun Fire board LED driver supporting two hardware families: clockboard LEDs and FHC LEDs.

Important symbols/configuration: per-LED set callbacks route to `__clockboard_set()` or `__fhc_set()`, with left LEDs treated as active-low and middle/right as active-high. `sunfire_led_generic_probe()` registers three LEDs per board from a small `led_type` descriptor table; right LEDs default to `heartbeat`.

Dependencies/integration: platform devices named `sunfire-clockboard-leds` or `sunfire-fhc-leds`, architecture-specific UPA/FHC register definitions, and one platform resource holding the hardware register address.

Risks/study notes: the driver uses `pdev->resource[0].start` directly as the device register pointer and does not ioremap anything here, so it depends on platform/arch mapping conventions. Active-low handling is asymmetric and encoded only in the left-LED cases.
