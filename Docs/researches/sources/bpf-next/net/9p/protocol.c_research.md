# Research: sources/bpf-next/net/9p/protocol.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/9p/protocol.c`
- Purpose: wire-format support for 9P message sizing, serialization, deserialization, and helpers for stats/dirents.
- Important symbols: `p9_msg_buf_size()`, `p9pdu_{vreadf,vwritef,readf,prepare,finalize,reset}()`, `p9stat_free()`, `p9stat_read()`, `p9dirent_read()`, low-level `pdu_read()` / `pdu_write()` helpers.
- Dependencies: public 9P types, `protocol.h`, tracepoints, endian helpers, iterator copy helpers.
- Integration role: central marshalling layer used by all client RPCs; format strings encode typed fields (`b/w/d/q/s/u/g/Q/S/D/T/R/A/?`).
- Risks: format-string protocol is powerful but brittle; many cases `BUG()` on unexpected type/fmt mismatches. Some message types use coarse fixed buffer budgets (`4k`, `8k`) rather than exact sizing. `pdu_read()` returns remaining bytes rather than bytes copied, so callers must understand that convention.
- Study notes: optional marker `?` only emits/parses following fields for `9P2000.u`/`9P2000.L`, which is how legacy vs extended stat formats are handled.
