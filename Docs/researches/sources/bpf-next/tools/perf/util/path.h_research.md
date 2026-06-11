# Research: sources/bpf-next/tools/perf/util/path.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/path.h`
- Purpose: declarations for path utilities.
- Important symbols: `path__join`, `path__join3`, `is_regular_file`, `is_directory`, `is_directory_at`.
- Dependencies/integration: forward-declares `struct dirent`.
- Risks/study notes: header omits `mkpath`, so that API is either private or declared elsewhere.
