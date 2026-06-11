# Research: sources/binutils-gdb/libdecnumber/decCommonSymbols.h

Source group: `group-000518-fe35c591fc6c`
Grouped report: `Docs/researches/groups/group-000518-fe35c591fc6c_research.md`

## `sources/binutils-gdb/libdecnumber/decCommonSymbols.h`
- Purpose: tiny symbol-renaming shim to avoid exported-name collisions in some libgcc builds.
- Important symbols/configuration:
  - Include guard `DECCOMMONSYMBOLS`.
  - Under `IN_LIBGCC2`, remaps `DECCOMBFROM` and `DECCOMBMSD` to `__decCOMBFROM` and `__decCOMBMSD`.
- Dependencies: consumed by `decCommon.c`; behavior depends entirely on whether `IN_LIBGCC2` is defined at compile time.
- Integration role: isolates table symbol names for embedded/runtime-library use without changing the rest of the implementation.
- Risks: very small file, but incorrect macro state here would produce link-time or ODR-style symbol conflicts rather than obvious compile failures.
- Study notes: this file matters only because `decCommon.c` exposes shared lookup tables when building the `QUAD` variant.
