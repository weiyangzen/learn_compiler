# Research: sources/binutils-gdb/libdecnumber/decQuad.c

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/decQuad.c`
- Purpose: instantiates the generic decFloat implementation for 128-bit `decQuad`.
- Important symbols/configuration: maps generic `decFloat*` names and constants (`DECPMAX`, `DECBYTES`, `DECECONL`, etc.) to `decQuad`/`DECQUAD_*`; includes shared implementation files `decCommon.c` and `decBasic.c`.
- Dependencies/integration: depends on `decContext.h`, `decQuad.h`, `decNumberLocal.h`, and the shared C fragments; this file is effectively a template specialization point.
- Risks/study notes: behavior is mostly hidden in included C fragments, so macro mapping correctness is critical; unlike `decSingle.c`, this variant includes arithmetic/basic-format support via `decBasic.c`.
