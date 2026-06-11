# Research: sources/bpf-next/tools/perf/util/pstack.h

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/pstack.h`
- Purpose: public API for the pointer stack utility.
- Important symbols: opaque `struct pstack` and the six exported functions.
- Dependencies/config: minimal, just `stdbool.h`.
- Integration role: header isolates users from concrete storage layout in `pstack.c`.
- Risks: API has no error returns for `push/remove`, so users cannot programmatically distinguish overflow/not-found.
- Study notes: intentionally tiny interface; no iteration helpers.
