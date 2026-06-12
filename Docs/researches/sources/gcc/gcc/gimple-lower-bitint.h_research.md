# Research: sources/gcc/gcc/gimple-lower-bitint.h

## Purpose
This header is a narrow export surface for `gimple-lower-bitint.cc`. It exists to expose one lowering-time analysis hook without pulling in the full implementation. The file is intentionally small: it defines the API boundary for building SSA conflict information around `_BitInt`-related GIMPLE statements.

## Important APIs/Data Structures
`build_bitint_stmt_ssa_conflicts (gimple *, live_track *, ssa_conflicts *, bitmap, ...)` is the only exported symbol. Its signature shows the core contract:
- a `gimple *` statement is the unit being analyzed,
- `live_track *` carries liveness state across the walk,
- `ssa_conflicts *` accumulates interference/conflict information,
- `bitmap` likely constrains the active SSA set,
- three callbacks let the caller customize per-tree handling for conflict insertion and lifetime transitions.

The file forward-declares `live_track` and `ssa_conflicts` instead of including their definitions, which keeps the dependency boundary small.

## Control Flow
There is no executable logic in the header. Control flow is implied by the callback-heavy API: callers hand one GIMPLE statement plus mutable tracking state into the lowering implementation, which then invokes the supplied hooks while scanning operands and live ranges.

## Dependencies
Direct dependencies are intentionally minimized to forward declarations plus the `gimple`, `tree`, and `bitmap` types that must already be visible to includers. The API couples this header to GCC SSA liveness/conflict infrastructure without exposing implementation details.

## Integration Points
This declaration is meant for passes that lower large `_BitInt` operations and need to update SSA interference information consistently with the rest of GCC’s register/SSA machinery. The callback parameters make it adaptable to different tracking policies without duplicating the bit-int-specific traversal logic.

## Risks
The interface is compact but brittle:
- the callback semantics are undocumented here, so misuse depends on out-of-band knowledge,
- forward declarations hide ownership/lifetime rules,
- any signature change fans out to all lowering users because there is only one central entry point.

## Test/Build Signals
Build-time signal is mainly linkage: if the implementation or callers drift, this declaration will fail at compile or link time. The sparse header also signals that correctness is validated indirectly through `_BitInt` lowering, SSA conflict construction, and whichever passes consume the resulting liveness/conflict data.
