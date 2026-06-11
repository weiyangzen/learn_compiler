# Research: sources/bpf-next/drivers/input/joystick/fsia6b.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/fsia6b.c`
- Purpose: serio driver for FlySky FS-iA6B iBus RC receiver, exposing 14 RC channels as absolute axes plus optional synthetic switch buttons.
- Important symbols/config: `switch_config` string parameter must be 14 chars of `'0'..'3'`; small state machine `SYNC/COLLECT/PROCESS` reconstructs 16-bit channel words from serial bytes; `fsia6b_axes[]` maps channels to `ABS_*`.
- Dependencies/integration: attaches to `SERIO_RS232` with `SERIO_FSIA6B`, uses interrupt-driven byte ingestion, then reports axes and generated `BTN_0+N` switch states.
- Risks/study notes: no visible validation that `switch_config` has length 14 before indexing in IRQ/probe paths; switch-state thresholds are hardcoded to `>1900` and `<1100`; packet parser trusts the fixed `0x4020` sync word and a strict 14-channel frame.
