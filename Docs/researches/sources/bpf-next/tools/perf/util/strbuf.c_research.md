# Research: sources/bpf-next/tools/perf/util/strbuf.c

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/strbuf.c`
- Purpose: dynamic string/buffer utility with overflow-aware growth, printf-style append, detach, and FD read helpers.
- Important symbols/config: global `strbuf_slopbuf` sentinel allows zero-allocation empty buffers; core APIs are `strbuf_init()`, `strbuf_release()`, `strbuf_detach()`, `strbuf_grow()`, `strbuf_add[ch/f]()`, and `strbuf_read()`.
- Dependencies/integration: uses `alloc_nr`, `zfree`, `realloc`, `vsnprintf`, and unistd `read`; used throughout perf for safe incremental string construction.
- Risks/study notes: `strbuf_addv()` correctly retries after growth using a copied `va_list`. `strbuf_read()` rolls back to the old length on read error, which is useful but means partial data is discarded by design.
