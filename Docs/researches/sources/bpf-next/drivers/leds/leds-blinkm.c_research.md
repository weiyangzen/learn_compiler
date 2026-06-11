# Research: sources/bpf-next/drivers/leds/leds-blinkm.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-blinkm.c`
- Purpose: Driver for BlinkM RGB modules, offering either three separate monochrome LEDs or one multicolor LED plus a device-specific `blinkm/` sysfs group.
- Important symbols/config: `blinkm_transfer_hw()` implements the odd command/read protocol, `blinkm_cmds[]` describes command shapes, and registration is split between `register_separate_colors()` and `register_multicolor()`.
- Integration/risks/study notes: depends on SMBus byte ops, optional multicolor class support, and runtime sysfs control. Visible issues worth studying: LED names are built in a stack buffer then assigned to `cdev.name`, and `blinkm_remove()` unconditionally unregisters three plain LEDs even when the multicolor path was used.
