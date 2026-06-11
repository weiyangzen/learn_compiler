# Research: sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr.h

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr.h`
Purpose: DSCR-specific helper header exposing SPR accessors and sysfs default accessors. Important symbols are `get_dscr()`, `set_dscr()`, `get_dscr_usr()`, `set_dscr_usr()`, `get_default_dscr()`, `set_default_dscr()`, constants like `DSCR_MAX`, `COUNT`, and sysfs paths, plus lightweight memory barriers. Integration spans all DSCR tests; study note is that helper functions call `exit(1)` on sysfs I/O failure, so they are test-oriented, not library-grade.
