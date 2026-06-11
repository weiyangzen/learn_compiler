# Research: sources/bpftrace/src/ast/passes/tracepoint_format_parser.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/tracepoint_format_parser.cpp`
- Purpose: parses tracefs tracepoint `format` files into `Struct` metadata for `args`.
- Important symbols: `TracepointFormatFileError`, `TracepointFormatParser::parse_format_file()`, `parse_section()`, `parse_field()`, `get_tracepoint_struct()`.
- Dependencies/integration: uses tracefs path helpers, BTF type lookup (`btf_->get_stype`), and produces `Field`/`Struct` objects with kernel address-space tagging.
- Risks/study notes: requires BTF data; special-cases `__data_loc` as kernel `int64`; array parsing treats `char[N]` as string and other arrays as `CreateArray`; structure size is derived from the last field’s offset plus size, so parser assumes format-file ordering covers full record layout.
