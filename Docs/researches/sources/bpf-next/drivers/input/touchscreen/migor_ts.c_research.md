# Research: sources/bpf-next/drivers/input/touchscreen/migor_ts.c

Source group: `group-002035-f7e73b7adfaf`
Grouped report: `Docs/researches/groups/group-002035-f7e73b7adfaf_research.md`

## `sources/bpf-next/drivers/input/touchscreen/migor_ts.c`
Purpose: threaded-I2C touchscreen driver for the Renesas MIGO-R platform controller. Important symbols/config: fixed enable sequence `migor_ts_ena_seq`, empty disable sequence, and ISR logic that sets register index 0, reads a 16-byte page, extracts swapped X/Y coordinates, and maps event bytes to pen-down/repeat/pen-up. Dependencies/integration: basic I2C master send/recv, threaded low-active IRQ, input open/close to enable/disable the controller, and simple suspend/resume wakeup handling. Risks/study notes: highly opaque protocol with magic offsets and constants; `migor_ts_dis_seq` is empty, so “disable” is only an empty I2C send under IRQ masking; allocations and IRQ management are manual, so error-path ownership matters.
