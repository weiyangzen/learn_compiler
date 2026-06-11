# Research: sources/binutils-gdb/gdb/solib-frv.h

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/solib-frv.h`
- Purpose: public constructor declaration for FR-V solib support.
- Exposes `make_frv_solib_ops`.
- Depends on `solib.h`.
- Integration role: selected by FR-V target code to install FDPIC-aware shared-library handling.
- Study note: public FR-V FDPIC helpers are not declared here, so they must be declared elsewhere or used via implementation-local knowledge not shown in this prompt.
