# Research: sources/binutils-gdb/gdbsupport/btrace-common.h

Source group: `group-000412-d63a59dc0357`
Grouped report: `Docs/researches/groups/group-000412-d63a59dc0357_research.md`

## `sources/binutils-gdb/gdbsupport/btrace-common.h`
- Purpose: shared branch-trace data model and configuration types.
- Important symbols: `btrace_block`, `btrace_format`, `btrace_cpu`, `btrace_config_{bts,pt}`, `btrace_data`, `btrace_target_info`, `btrace_read_type`, `btrace_error`.
- Dependencies: `CORE_ADDR`, `gdb_byte`, `ptid_t`, `std::vector`.
- Integration role: defines the cross-component representation for per-thread control-flow traces and tracing configuration.
- Risks/study notes: `btrace_data` stores format-specific payload in a union with manual lifetime management and move-only semantics; callers must respect `format` before touching `variant`.
