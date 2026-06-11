# Research: sources/bpf-next/drivers/input/keyboard/nspire-keypad.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/nspire-keypad.c`
- Purpose: TI-Nspire keypad matrix driver backed by dedicated keypad scan hardware.
- Important symbols/config: MMIO registers `KEYPAD_SCAN_MODE`, `KEYPAD_CNTL`, `KEYPAD_INT*`, `KEYPAD_DATA`; open path computes scan timing from clock rate and DT `scan-interval`/`row-delay`; IRQ handler diffs per-row bitmaps from hardware memory.
- Dependencies/integration: DT-only platform device, clocked keypad block, `matrix_keypad_build_keymap()`, standard IRQ-driven input device.
- Risks/study notes: probe temporarily enables clock just to clear/disable interrupts; debug print at end swaps `row_delay` and `scan_interval` positions; active-low handling flips row bits in software rather than via GPIO polarity.
