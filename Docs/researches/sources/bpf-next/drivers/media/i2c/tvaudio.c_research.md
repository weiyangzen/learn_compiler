# Research: sources/bpf-next/drivers/media/i2c/tvaudio.c

Source group: `group-002152-9eff54f081c2`
Grouped report: `Docs/researches/groups/group-002152-9eff54f081c2_research.md`

## `sources/bpf-next/drivers/media/i2c/tvaudio.c`
- Purpose: generic multi-chip TV-audio decoder / audio-mux driver; one source file embeds chip-specific logic for many legacy parts and wraps them behind a common V4L2 subdev/control/tuner interface.
- Important symbols/config: `CHIPDESC` is the core descriptor table entry (address range, capabilities, init sequence, control mapping, callbacks); `CHIPSTATE` stores shadow registers, V4L2 controls, current mode/input, and an async mode-check thread; `chiplist[]` maps concrete chips like `tda9840`, `tda9874a`, `tda9875`, `tea63xx/6420`, `tda8425`, `pic16c54`, `ta8874z` to shared logic.
- Dependencies/integration/risks: integrates via a fake single I2C ID (`"tvaudio"`) and runtime chip detection by address plus `checkit()`; heavy use of module parameters controls which chip families are probed; notable risks are global mutable per-chip state (`tda9874a_*`) shared across devices, mutation of global `desc->flags` during probe, and the explicit `FIXME` that shadow register updates in `chip_cmd()` are not fully trustworthy.
