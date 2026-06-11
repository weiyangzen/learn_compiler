# Research: sources/binutils-gdb/sim/ppc/inline.h

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/inline.h`
- Purpose: macro framework controlling whether each simulator subsystem is compiled as normal extern functions, static functions, or inline/static functions.
- Important symbols: `INLINE_*`, `EXTERN_*`, and `STATIC_INLINE_*` macro families for each subsystem (`SIM_ENDIAN`, `BITS`, `CORE`, `VM`, `CPU`, `SEMANTICS`, etc.).
- Dependencies: `ansidecl.h` and many compile-time policy macros such as `*_INLINE`, `INCLUDE_MODULE`, `INLINE_MODULE`, `INLINE_LOCALS`.
- Integration role: the core compile-time ABI contract for psim’s inlining strategy; included broadly by simulator sources.
- Risks/study notes: correctness depends on matching `_FOO_C_` include guards and inline flags; small macro mistakes propagate widely. This file is important for understanding why many sources are written as include-safe `.c` modules.
