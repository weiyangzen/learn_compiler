# Research: sources/bpf-next/drivers/input/joystick/walkera0701.c

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/joystick/walkera0701.c`
- Purpose: parport/input driver for the Walkera WK-0701 transmitter, decoding pulse timing from the parallel-port ACK line.
- Important symbols: singleton `w_dev`; `walkera0701_irq_handler()` measures pulse widths; `timer_handler()` samples ACK after a delay; `walkera0701_parse_frame()` validates checksums and extracts 8 channel values.
- Configuration/protocol: timing constants (`SYNC_PULSE`, `BIN0_PULSE`, `BIN1_PULSE`, analog pulse windows) define frame sync and per-symbol decoding. One module parameter selects the parport number.
- Dependencies/integration: uses `parport`, IRQ callbacks, and `hrtimer`; registers one input device with multiple analog axes plus `BTN_GEAR_DOWN`.
- Risks: global single-device design; protocol decoding is highly timing-sensitive; `walkera0701_parse_frame()` reports events but never calls `input_sync()`, which looks like a visible behavioral gap.
- Study notes: read `walkera0701_irq_handler()` and `walkera0701_parse_frame()` together; this driver is mostly a pulse-decoder with thin input glue around it.
