# Research: sources/bpf-next/drivers/s390/char/sclp_rw.h

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_rw.h`
- Purpose: data structure definitions and API for SCLP line-mode read/write buffering.
- Important symbols: packed console message structs (`mto`, `go`, `mdb`, `msg_buf`), `struct sclp_buffer`, `NR_EMPTY_MSG_PER_SCCB`, and the buffer manipulation/emission prototypes.
- Dependencies/integration: consumed by `sclp_rw.c` and console/tty front-ends.
- Risks/study notes: `struct sclp_buffer` embeds a `struct sclp_req`, so buffer lifetime must outlive asynchronous request completion.
