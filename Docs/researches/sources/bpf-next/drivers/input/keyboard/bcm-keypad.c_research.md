# Research: sources/bpf-next/drivers/input/keyboard/bcm-keypad.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/bcm-keypad.c`
- Purpose: Broadcom matrix keypad controller driver using MMIO registers plus threaded IRQ reporting.
- Important symbols/config: register offsets/bitfields (`KPCR`, `KPIOR`, `KPEMR`, `KPSSR`, `KPIMR`, `KPICR`); runtime state in `struct bcm_kp`; DT-derived dimensions, debounce filter settings, row/column output choice, pull-up mode, and optional clock rate.
- Dependencies/integration: depends on OF properties, matrix-keypad helpers for keymap construction, common clock API, threaded IRQs, and platform MMIO resources.
- Risks: hardware state depends heavily on DT correctness; `bcm_kp_start()` appears to assign `last_state[0]` twice and never initialize `last_state[1]`, which is worth validating; pull-up mode inverts sensed meaning, so polarity bugs would misreport presses.
- Study notes: IMR values are synthesized from row/column count; edge mode is hardcoded to both edges for every slot; device is powered/configured on input open and stopped on close.
