# Research: sources/bpf-next/drivers/comedi/drivers/adq12b.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/adq12b.c`
- ISA Comedi driver for the MicroAxial ADQ12-B using jumper-selected I/O base, AI polarity, and AI input mode. Important symbols are the CTREG/STINR/OUTBR register map, cached `last_ctreg`, dual range tables, `adq12b_ai_insn_read()`’s mux-settle delay, and per-bit relay-style DO updates through `ADQ12B_OUTBR`.
- Integration is minimal and synchronous only: one AI subdevice, 5-bit DI, 8-bit DO, no pacer/cmd support despite timer register definitions. Study risk: reading `ADQ12B_ADLOW` both triggers and retriggers conversions, so acquisition sequencing depends on side effects rather than an explicit trigger register.
