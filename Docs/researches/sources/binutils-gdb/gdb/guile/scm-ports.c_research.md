# Research: sources/binutils-gdb/gdb/guile/scm-ports.c

Source group: `group-000315-dfe5c5076686`
Grouped report: `Docs/researches/groups/group-000315-dfe5c5076686_research.md`

## `sources/binutils-gdb/gdb/guile/scm-ports.c`
- Purpose: bridges Guile ports to GDB I/O and target memory. It exposes read-only accessors for GDB stdio ports, temporary output/error redirection helpers, and `open-memory` ports backed by inferior memory.
- Important symbols: `ioscm_file_port` adapts a Scheme port to GDB `ui_file`; `ioscm_memory_port` tracks `[start,end)`, `size`, and current offset; `stdio_port_desc`/`memory_port_desc` define Guile port types; `gdbscm_initialize_ports` installs exported procedures and keywords `#:mode`, `#:start`, `#:size`.
- Dependencies/integration: uses Guile port APIs (`scm_make_port_type`, `scm_set_port_*`), GDB UI streams (`gdb_stdout`, `gdb_stderr`, `redirectable_*`, `ui_out_redirect_pop`), and target memory APIs (`target_read_memory`, `target_write_memory`). The pretty-printer and general Scheme runtime can reuse these ports for debugger I/O and raw memory access.
- Risks: `open-memory` defaults the end bound to `~(CORE_ADDR) 0`, so the max address is intentionally excluded; seek/write semantics are strict and raise Scheme errors on overflow or out-of-range access; stdout redirection logic is subtle because the helper updates `current_uiout` and `redirectable_stderr`, so behavior depends on GDB’s UI redirection conventions.
- Study notes: `ioscm_parse_mode_bits` allows only `r`, `w`, optional `+`, `0`, `b`; empty memory ranges are forced unbuffered; stdio reads are only honored for `input_port_scm`, and writes escape only NUL bytes as `"\\000"`.
