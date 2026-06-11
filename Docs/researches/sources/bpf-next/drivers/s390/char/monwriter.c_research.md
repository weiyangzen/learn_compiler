# Research: sources/bpf-next/drivers/s390/char/monwriter.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/monwriter.c`
- Purpose: misc character driver for writing APPLDATA monitor records to z/VM.
- Important symbols/config: `MONWRITE_MAX_DATALEN`, global `mon_max_bufs`, per-open `struct mon_private`, buffered records `struct mon_buf`, and the header/data state machine in `monwrite_write()`.
- Dependencies/integration: uses `asm/appldata.h` `appldata_asm()` and `asm/monwriter.h` record header definitions; exposed as misc device `monwriter`.
- Risks: `mon_buf_count` is global and not protected by a global lock across file instances; partial writes are stateful and errors reset parsing state; close path auto-stops interval records by issuing `APPLDATA_STOP_REC`.
- Study notes: non-event records are retained in a per-file list so later STOP requests can match on header identity; generated event records are emitted immediately and then freed.
