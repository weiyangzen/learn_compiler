# Research: sources/bpf-next/tools/perf/util/parse-sublevel-options.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/parse-sublevel-options.h`
- Purpose: declares the simple sublevel option table and parser.
- Important symbols: `struct sublevel_option`, `perf_parse_sublevel_options`.
- Dependencies/integration: caller provides mutable `int *value_ptr` destinations.
- Risks/study notes: API is intentionally minimal and untyped beyond `int`.
