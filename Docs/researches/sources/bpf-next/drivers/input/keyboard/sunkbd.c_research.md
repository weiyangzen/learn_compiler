# Research: sources/bpf-next/drivers/input/keyboard/sunkbd.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/sunkbd.c`
Sun serial keyboard driver with explicit protocol handling for reset, layout query, LED control, key click, and bell state. The interrupt path doubles as a protocol state machine (`reset`, `layout`) and key event source, while `sunkbd_reinit()` restores LEDs/beeps after keyboard reset using a workqueue and wait queue. Integration is through serio matching both explicit Sun protocol and `SERIO_UNKNOWN` probe mode; study notes are that state is timing-sensitive and the driver carefully pauses RX when toggling `enabled`.
