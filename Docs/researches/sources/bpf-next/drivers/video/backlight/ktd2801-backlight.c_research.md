# Research: sources/bpf-next/drivers/video/backlight/ktd2801-backlight.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/ktd2801-backlight.c`
Backlight driver for KTD2801 using the generic ExpressWire LED timing layer instead of bespoke bit-banging. Important elements are `struct ktd2801_backlight`, static `ktd2801_timing`, `was_on` state tracking, and `ktd2801_update_status()` which powers off on blank and otherwise enables once then writes an 8-bit brightness value. Dependencies are `linux/leds-expresswire.h`, a `ctrl` GPIO, firmware brightness properties, and the imported `EXPRESSWIRE` namespace. Study note: this driver delegates signaling correctness almost entirely to the shared ExpressWire helper.
