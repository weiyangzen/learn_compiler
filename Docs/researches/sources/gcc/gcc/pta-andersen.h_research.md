# Research: sources/gcc/gcc/pta-andersen.h

## Purpose
This header provides the public declaration for the Andersen-style points-to solver used by GCC's pointer-analysis subsystem.

## Important APIs/Data Structures
- `namespace pointer_analysis { void solve_constraints (void); }`: the only exported symbol in this header. It presents the solver as a single phase entry point with no explicit parameters, implying that inputs and outputs live in shared global analysis state managed elsewhere.

## Control Flow
The header itself has no executable logic. Its role in control flow is contractual: clients include it to call `pointer_analysis::solve_constraints()`, which is implemented in `pta-andersen.cc`.

## Dependencies
- Minimal dependency surface: this header avoids including heavy GCC headers and instead relies on consumers already being in a translation unit where the declaration is meaningful.
- Protected by `PTA_ANDERSEN_H` include guards.

## Integration Points
- It is included by `pta-andersen.cc`, which supplies the implementation.
- Other pointer-analysis code can include this header to invoke the solver without exposing internal graph structures, SCC helpers, or bitmap machinery.

## Risks
- The API is intentionally narrow; because it has no explicit context parameter, callers must know that solver state is implicit and global.
- Any future need for alternate solver instances or re-entrant execution would require redesign beyond this header's current signature.

## Test/Build Signals
- Build success is the main signal here: the declaration must stay synchronized with the implementation in `pta-andersen.cc`.
- The small surface area lowers header maintenance risk but also means behavior can only be validated indirectly through the implementation and higher-level pointer-analysis tests.
