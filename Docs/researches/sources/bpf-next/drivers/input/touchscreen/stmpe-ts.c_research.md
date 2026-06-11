# Research: sources/bpf-next/drivers/input/touchscreen/stmpe-ts.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/stmpe-ts.c`
- Purpose: touchscreen child driver for STMPE MFD chips, using the STMPE ADC/FIFO touchscreen block.
- Key symbols/config: `stmpe_init_hw()` programs averaging, delays, Z fraction, drive current, FIFO threshold, and XYZ mode; IRQ handler disables TSC, reads one XYZ sample, flushes FIFO, reenables TSC, and schedules delayed release polling.
- Dependencies/integration: tightly coupled to STMPE core helpers (`stmpe_enable`, `stmpe_set_bits`, `stmpe_block_read`, `stmpe811_adc_common_init`), platform child IRQ `"FIFO_TH"`, single-touch input with `touchscreen_parse_properties()`.
- Risks/study notes: comments document silicon/FIFO bugs and the driver works around them by disabling TSC during reads plus delayed polling for release; release logic depends on `INT_STA` polling heuristics rather than clean hardware edge semantics.
