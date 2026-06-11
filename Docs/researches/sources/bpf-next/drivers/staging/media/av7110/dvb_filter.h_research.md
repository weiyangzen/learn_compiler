# Research: sources/bpf-next/drivers/staging/media/av7110/dvb_filter.h

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/av7110/dvb_filter.h`
Shared ABI-ish header for DVB stream helpers: it defines PES/TS constants, `struct dvb_filter_pes2ts`, `struct ipack`, plus audio/video info structs and the `dvb_filter_get_ac3info()` prototype. Dependencies are media demux types and kernel slab headers; it is the common type/constant layer for the AV7110 packet code. Study notes: `struct ipack` carries all parser state, and `MMAX_PLENGTH`/stream ID macros are central to the repacker; risk is that many semantics are implicit rather than documented here.
