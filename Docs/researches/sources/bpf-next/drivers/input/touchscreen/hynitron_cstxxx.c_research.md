# Research: sources/bpf-next/drivers/input/touchscreen/hynitron_cstxxx.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/hynitron_cstxxx.c`
- Purpose: Hynitron CST3xx driver derived from vendor behavior, with bootloader entry, firmware-info validation, and multitouch reporting over an undocumented protocol.
- Important symbols: chip ops table `hynitron_ts_chip_data`; low-level I2C helpers; firmware-info commands/check codes; touch parser `cst3xx_touch_report()` with custom stop command; input init via `cst3xx_input_dev_int()`.
- Dependencies/integration: reset GPIO is mandatory here; OF provides one chip profile (`cst340` -> `cst3xx_data`); IRQ handler delegates to chip-specific report callback.
- Risks/study notes: comments explicitly admit lack of datasheet and guessed register semantics; touch parsing uses magic bytes and fixed 28-byte buffer sized for 5 contacts; bootloader/probing timing is retry-heavy and hardware-sensitive.
