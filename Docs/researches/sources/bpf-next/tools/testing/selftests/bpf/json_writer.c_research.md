# Research: sources/bpf-next/tools/testing/selftests/bpf/json_writer.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/json_writer.c`
- Purpose: streaming JSON writer that manages commas, nesting, pretty-printing, and basic JSON scalar/collection emission.
- Important symbols: opaque `struct json_writer`, internal helpers `jsonw_indent/eol/eor/puts/begin/end`, public APIs `jsonw_new/destroy/pretty/reset/name/start_* / end_*`, and typed field/value writers.
- Dependencies/integration: paired with `json_writer.h`; pure userspace utility code.
- Risks/study notes: string escaping is limited to common C escapes and does not emit Unicode escapes. `jsonw_destroy()` asserts depth is zero, so unmatched object/array boundaries are programmer errors.
