# Research: sources/bpf-next/tools/perf/util/path.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/path.c`
- Purpose: path formatting and lightweight file-type helpers.
- Important symbols: `mkpath`, `path__join`, `path__join3`, `is_regular_file`, `is_directory`, `is_directory_at`, and internal `cleanup_path`.
- Dependencies/integration: used by other util code for cache/path assembly and directory probing.
- Risks/study notes: `mkpath` truncation falls back to literal `"/bad-path/"`; `cleanup_path` only strips leading `./` and extra slashes, not general normalization.
