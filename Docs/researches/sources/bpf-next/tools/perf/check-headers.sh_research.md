# Research: sources/bpf-next/tools/perf/check-headers.sh

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/check-headers.sh`
Purpose: validates that perf’s copied kernel headers/support files stay synchronized with their kernel-source originals, with explicit exceptions.

Important symbols/configuration:
- `FILES`, `SYNC_CHECK_FILES`, `BEAUTY_FILES` enumerate copy sets.
- `check`, `check_2`, `beauty_check` perform `diff` against original paths.
- `check_ignore_some_hunks()` allows file-specific ignore patterns via `tools/perf/check-header_ignore_hunks/...`.
- `FAILURES[]` accumulates mismatches and prints reproducible `diff -u` commands.

Dependencies:
- Assumes a kernel-source style tree (`../../include` check).
- Uses `diff`, `grep`, `wc`, `readlink`, shell arrays, and path conventions under `tools/perf`.

Integration role:
- Maintenance script for vendored headers, syscall tables, and “beauty” input files used by perf code generators.

Risks:
- Uses `eval` to run constructed diff commands.
- Path/layout sensitive; detached tarballs are intentionally skipped.
- Ignore rules can hide real drift if over-broad.

Study notes:
- Good map of which external kernel files perf mirrors and which local copies feed trace beautifier generation.
