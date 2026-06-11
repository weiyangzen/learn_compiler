# Research: sources/bpf-next/drivers/s390/char/sclp_rw.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_rw.c`
- Purpose: shared formatter/emitter for SCLP line-mode message buffers.
- Important symbols: `sclp_make_buffer()/sclp_unmake_buffer()`, message assembly helpers `sclp_initialize_mto()` / `sclp_finalize_mto()`, `sclp_write()`, `sclp_emit_buffer()`, and completion callback `sclp_writedata_callback()`.
- Dependencies/integration: used by `sclp_con.c` and likely tty paths; relies on `sclp_register()` for `EVTYP_MSG_MASK` and the core request queue for `WRITE_EVENT_DATA`.
- Risks: output formatting expands escapes manually and only partially models terminal semantics (`\r`/`\b`/`\t` caveats are documented); failed sends may retry only once and may compact processed event buffers before requeueing.
- Study notes: buffer metadata lives at the end of the same page as the SCCB payload, maximizing available SCCB space while keeping one-page ownership.
