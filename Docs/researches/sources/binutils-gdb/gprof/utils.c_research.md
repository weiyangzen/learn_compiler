# Research: sources/binutils-gdb/gprof/utils.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/utils.c`
Purpose: common symbol-name printing helpers for reports.

Important symbols: `print_name_only` optionally demangles via `bfd_demangle`, appends file/line/address context depending on `line_granularity`, `inline_file_names`, and `print_path`; `print_name` adds cycle/index decorations.

Dependencies/integration: uses global output flags and `core_bfd`; consumed by flat-profile and likely call-graph printers.

Risks/study notes: output is presentation-stable enough to affect tests/tools that scrape `gprof` output.
