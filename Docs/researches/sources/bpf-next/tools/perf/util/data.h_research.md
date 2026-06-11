# Research: sources/bpf-next/tools/perf/util/data.h

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/data.h`
- Purpose: public definition of perf data file/directory wrappers and their APIs.
- Important symbols/config:
  - `struct perf_data_file` abstracts fd vs `FILE *`, path, size.
  - `struct perf_data` wraps one logical perf data target plus directory metadata (`dir.version`, `dir.files`, `dir.nr`).
  - Inline helpers expose mode/type checks and fd accessors.
  - Declares directory helpers, rotation, size computation, and kcore/kallsyms utilities.
- Dependencies: stdio, unistd, Linux integer types.
- Integration role: shared ABI within perf util code for any component that needs to read/write `perf.data`.
- Risks:
  - `perf_data__is_single_file()` depends on `dir.version == PERF_DIR_SINGLE_FILE`; callers need consistent initialization.
- Study notes:
  - The comments are unusually clear and worth reading before `data.c`; they explain why `path` and `file.path` differ in directory mode.
