# Research: sources/bpf-next/drivers/input/keyboard/pxa27x_keypad.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/pxa27x_keypad.c`
Platform input driver for the Marvell/PXA27x keypad block, covering matrix keys, direct keys, and up to two rotary encoders. Key logic is split across property parsing (`marvell,*`, `matrix_keypad_*` helpers), scan/report paths for `KPAS`/`KPDK`/`KPREC`, and open/close plus sleep PM that gate the keypad clock and wake IRQ. Integration is as `pxa27x-keypad` with OF match `marvell,pxa27x-keypad`; visible risk is a likely rotary bug in `pxa27x_keypad_scan_rotary()` where the loop always calls `report_rotary_event(keypad, 0, ...)`, so encoder 1 appears to be reported through slot 0.
