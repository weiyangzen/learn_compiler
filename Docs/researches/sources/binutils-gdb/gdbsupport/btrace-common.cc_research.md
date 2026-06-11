# Research: sources/binutils-gdb/gdbsupport/btrace-common.cc

Source group: `group-000412-d63a59dc0357`
Grouped report: `Docs/researches/groups/group-000412-d63a59dc0357_research.md`

## `sources/binutils-gdb/gdbsupport/btrace-common.cc`
- Purpose: implementation helpers for branch-trace data formatting and lifecycle.
- Important symbols: `btrace_format_string`, `btrace_format_short_string`, `btrace_data::fini`, `btrace_data::empty`, `btrace_data::clear`, `btrace_data_append`.
- Dependencies: `btrace-common.h`, allocation helpers like `xfree`, and `internal_error`.
- Integration role: centralizes common handling for BTS and Intel PT trace blobs used by both debugger and server components.
- Risks/study notes: ownership differs by format (`new std::vector` vs raw `gdb_byte *`), so correct `format` tagging is critical; PT append reallocates and copies whole buffers.
