# Research: sources/binutils-gdb/sim/common/sim-inline.h

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-inline.h`
- Purpose: macro framework controlling whether simulator modules are declared normally, exposed as static-included code, or marked inline.
- Important symbols: mode bits `H_REVEALS_MODULE`, `C_REVEALS_MODULE`, `INLINE_GLOBALS`, `INLINE_LOCALS`, defaults like `ALL_H_INLINE`/`ALL_C_INLINE`, and per-module macros such as `INLINE_SIM_FPU`, `EXTERN_SIM_CORE_P`, `STATIC_INLINE_SIM_ENDIAN`.
- Dependencies: compiler feature macros, `ansidecl.h`, and module-specific `*_C` include guards.
- Integration role: foundational build/configuration layer that changes linkage/visibility of most common-sim code without changing source bodies.
- Risks: very macro-dense, easy to misconfigure, and comments note extreme compiler memory usage; correctness depends on subtle interactions of include order and `*_C` guard macros.
- Study notes: the long comment is effectively design documentation; it explains why headers may include `.c` files and how exported/static copies coexist.
