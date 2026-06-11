# Research: sources/bpf-next/drivers/input/touchscreen/wm97xx-core.c

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/touchscreen/wm97xx-core.c`
- Purpose: common framework for WM9705/WM9712/WM9713 touchscreen codecs, including input registration, pen IRQ/polling logic, AUX ADC access, GPIO helpers, machine-specific ops, battery subdevice creation, and PM.
- Important symbols/config: module params `abs_x`, `abs_y`, `abs_p`; exported helpers `wm97xx_reg_read/write()`, `wm97xx_read_aux_adc()`, GPIO helpers, suspend-mode configuration, and machine-op registration; `wm97xx_ts_reader()` drives recurring polling through `RC_VALID/RC_PENUP/RC_AGAIN`; `_wm97xx_probe()` selects `wm9705_codec`, `wm9712_codec`, or `wm9713_codec` by AC97 vendor ID.
- Dependencies: AC97 bus or MFD platform path, workqueues, input core, optional machine ops callbacks, and optional battery/touch child platform devices.
- Integration role: this is the real owner of the input device and runtime sampling policy; codec-specific files only provide sampling/programming callbacks.
- Risks/study notes: behavior depends heavily on global module params and optional machine ops; suspend/resume sometimes bypasses cached writes intentionally; pen IRQ fallback to polling is built in if IRQ setup is absent or fails.
