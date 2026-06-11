# Research: sources/bpf-next/drivers/leds/leds-wm831x-status.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-wm831x-status.c`
Purpose: WM831x status LED driver with hardware source selection and limited hardware blink profiles.

Important symbols/configuration: `wm831x_status` caches the full control register, source selection, blink mode parameters, and brightness under a mutex plus spinlock. `wm831x_status_blink_set()` accepts only a small discrete set of `delay_on` values and `delay_off / delay_on` ratios, translating them into hardware fields. Sysfs attribute `src` switches the LED source among `otp`, `power`, `charger`, and `soft`.

Dependencies/integration: platform resource supplies the control register address; platform/chip data may provide names, default trigger, and default source; register I/O goes through WM831x MFD helpers.

Risks/study notes: `wm831x_status_set()` ignores the return value of `wm831x_reg_write()`. `src_store()` returns success even for unmatched strings, so invalid writes are silently ignored.
