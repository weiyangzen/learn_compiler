# Research: sources/bpf-next/drivers/input/touchscreen/touchit213.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/touchit213.c`
- Purpose: simple RS-232 driver for Sahara TouchIT-213, decoding fixed 5-byte packets into absolute X/Y plus touch state.
- Key symbols/config: packet format uses a status byte with `0x80` framing and a low touch bit; interrupt handler accumulates five bytes, validates synchronization on byte 0, then reports `(x_msb<<7)|x_lsb` and `(y_msb<<7)|y_lsb`.
- Dependencies/integration: serio RS232 subsystem, plain single-touch input device registration keyed by `SERIO_TOUCHIT213`.
- Risks/study notes: no checksum or timeout recovery beyond first-byte resynchronization; `csum` field exists in `struct touchit213` but is unused in visible code.
