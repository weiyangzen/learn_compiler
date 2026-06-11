# Research: sources/bpf-next/tools/perf/util/parse-branch-options.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/parse-branch-options.h`
- Purpose: small header exposing branch option parsers.
- Important symbols: `parse_branch_stack`, `parse_branch_str`.
- Dependencies/integration: relies on `struct option` and `__u64` mode storage.
- Risks/study notes: no local validation helpers are exposed; callers are expected to supply initialized mode storage.
