# Research: sources/bpftool/src/json_writer.c

Source group: `group-004685-4db316d046a3`
Grouped report: `Docs/researches/groups/group-004685-4db316d046a3_research.md`

## `sources/bpftool/src/json_writer.c`
- Purpose: minimal streaming JSON writer with stateful comma/indent handling, used pervasively by bpftool’s JSON output mode.
- Important symbols/config: `struct json_writer` tracks `FILE *out`, nesting depth, pretty-print flag, and pending separator; `jsonw_begin/end`, `jsonw_name`, and the typed emitters build all object/array/value output incrementally.
- Dependencies/integration: standalone except for standard libc; all bpftool commands rely on its formatting guarantees through the global `json_wtr`.
- Risks/study notes: `jsonw_vprintf_enquote()` wraps formatted text in quotes without escaping embedded JSON-special characters, so callers must ensure content is safe; `jsonw_puts()` only handles basic C escapes and does not encode arbitrary control bytes or Unicode escapes; the header advertises some float APIs that are compiled out here under `#ifdef notused`.
