# Research: sources/bpf-next/drivers/leds/flash/leds-as3645a.c

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/flash/leds-as3645a.c`
- Purpose: I2C flash-controller driver for AS3645A/LM3555-class hardware, exposing both a flash/assist LED and a separate indicator LED, plus V4L2 integration for both.
- Important symbols/configuration: register access is raw SMBus (`as3645a_read/write`). `struct as3645a` caches mode, timeout, flash/assist/indicator currents, DT nodes, and strobe source. Key setup helpers are `as3645a_set_current()`, `as3645a_set_timeout()`, `as3645a_set_control()`, and `as3645a_detect()`.
- Dependencies/integration: requires firmware child nodes with `reg = 0` for flash and `reg = 1` for indicator. It registers one `led_classdev_flash`, one plain `led_classdev`, and corresponding V4L2 flash/indicator devices.
- Risks/study notes: the file defines `struct mutex mutex` but none of the operational callbacks visibly lock it; concurrency is therefore largely unmanaged despite hardware state being shared across LED modes. `lm3555` support is implied by comments but not by separate ID matching here. The `as3645a_current_to_reg()` helper’s `is_flash` branch names look inverted relative to the min/max constants it uses, so that path deserves careful validation.
