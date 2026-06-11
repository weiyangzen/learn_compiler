# Research: sources/binutils-gdb/libdecnumber/decContextSymbols.h

Source group: `group-000519-439e864dd418`
Grouped report: `Docs/researches/groups/group-000519-439e864dd418_research.md`

## `sources/binutils-gdb/libdecnumber/decContextSymbols.h`
- Purpose: symbol remapping layer for libgcc builds.
- Important symbols/config: under `IN_LIBGCC2`, public names like `decContextDefault` and tables like `DECPOWERS` are macro-renamed to internal `__dec...` symbols.
- Dependencies: only the preprocessor; included from `decContext.h`.
- Integration role: avoids symbol collisions and exposes libgcc-private names without changing source call sites.
- Risks: only partial API coverage is remapped here; missing remaps would create inconsistent linkage behavior between normal builds and `IN_LIBGCC2`.
- Study notes: this file is part of ABI/toolchain packaging rather than arithmetic logic.
