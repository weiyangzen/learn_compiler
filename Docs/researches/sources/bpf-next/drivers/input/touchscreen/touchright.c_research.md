# Research: sources/bpf-next/drivers/input/touchscreen/touchright.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/touchright.c`
- Purpose: simple RS-232 Touchright driver parsing 5-byte packets into 9-bit X/Y and touch state.
- Key symbols/config: framing requires byte 0 masked with `TR_FORMAT_STATUS_MASK` to equal `0x40`; once `TR_LENGTH` bytes arrive, X and Y are reconstructed from shifted payload bytes and reported with `BTN_TOUCH`.
- Dependencies/integration: serio RS232, single-touch input registration under `SERIO_TOUCHRIGHT`.
- Risks/study notes: unlike `touchit213`, the handler only advances when the first byte currently looks like a status byte, so desynchronization handling is very minimal; no pressure or filtering support exists.
