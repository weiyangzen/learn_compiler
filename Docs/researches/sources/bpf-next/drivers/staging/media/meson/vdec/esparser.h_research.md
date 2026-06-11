# Research: sources/bpf-next/drivers/staging/media/meson/vdec/esparser.h

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/esparser.h`
- Purpose: public declarations for the elementary-stream parser support code.
- Important symbols: `esparser_init()`, `esparser_power_up()`, `esparser_queue_eos()`, `esparser_queue_all_src()`, `ESPARSER_MIN_PACKET_SIZE`.
- Integration role: used by the VDEC core to initialize the parser and schedule input feeding.
- Study notes: the queueing model is async workqueue driven, not direct from `QBUF`.
