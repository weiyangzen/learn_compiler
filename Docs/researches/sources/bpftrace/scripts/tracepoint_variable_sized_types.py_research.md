# Research: sources/bpftrace/scripts/tracepoint_variable_sized_types.py

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/scripts/tracepoint_variable_sized_types.py`
Purpose: scan kernel tracepoint `format` files and report field types that appear with multiple sizes, to validate `TracepointFormatParser::adjust_integer_types()`. Important behavior: parses `/sys/kernel/debug/tracing/events/*/*/format`, ignores arrays/pointers, groups by base field type, prints only types with more than one observed size. Dependencies/integration: diagnostic script against a live kernel tracing filesystem. Risks/study notes: parser is string-fragile against format layout changes; output is advisory only and not tied to automated tests.
