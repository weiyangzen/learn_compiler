# Research: sources/bpf-next/drivers/input/misc/max7360-rotary.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/max7360-rotary.c`
- Purpose: Rotary encoder input driver for the MAX7360 MFD, using the parent regmap and parent interrupt to report relative or absolute rotation.
- Important symbols/config: `struct max7360_rotary` holds axis mode, step count, rollover, debounce, and current absolute position. `max7360_rotary_hw_init()` programs `MAX7360_REG_RTRCFG`; `max7360_rotary_report_event()` converts signed counter deltas into REL or ABS events.
- Dependencies: Parent MAX7360 regmap/MFD definitions, platform device, fwnode properties on the parent, input core, PM wake IRQ helpers.
- Integration role: `probe()` pulls the parent regmap and parent-named IRQ `"inti"`, reads rotary properties from the parent node, registers an input device, initializes hardware, and enables wakeup support. IRQ handler reads `MAX7360_REG_RTR_CNT` and reports signed 8-bit deltas.
- Risks: Absolute mode uses `steps` as the modulus/max and initializes ABS range to `0..steps`, but clamping logic uses `maxval - 1`; that asymmetry is worth watching when interpreting user-visible range. Properties are read from `dev->parent`, not the child platform device, which is important for DT layout.
- Study notes: Small driver; the main distinction is REL vs ABS semantics. Hardware counter appears to deliver accumulated signed deltas, not single-step events.
