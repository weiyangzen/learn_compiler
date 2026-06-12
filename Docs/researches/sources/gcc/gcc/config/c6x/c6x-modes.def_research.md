# Research: sources/gcc/gcc/config/c6x/c6x-modes.def

## Purpose
This definition file declares extra machine modes needed by the TI C6x backend, mainly small integer vector modes and fixed-point vector modes.

## Important APIs/Data Structures
- `VECTOR_MODES (INT, 4);` and `VECTOR_MODES (INT, 8);` request integer vector mode families such as `V4QI`, `V2HI`, `V8QI`, `V4HI`, and `V2SI`.
- `VECTOR_MODE (FRACT, SQ, 2);` and `VECTOR_MODE (FRACT, HQ, 2);` add `V2SQ` and `V2HQ` fract vector modes.

## Control Flow
- GCC mode-generation machinery includes this file while constructing the mode table for the C6x target.
- The declared modes then become available to machine descriptions, register allocation, and RTL expansion.

## Dependencies
- Depends on GCC’s `modes.def` include conventions and macros like `VECTOR_MODES` and `VECTOR_MODE`.
- Consumed by the C6x backend and any generated machine-mode tables.

## Integration Points
- Provides backend-specific mode availability for vectorized and fixed-point operations on C6x.
- The machine description and expanders can rely on these modes existing once this file is included.

## Risks
- Mode additions are compiler-global for the target and can affect pattern matching, cost modeling, and legality checks.
- The file is small, but mistakes here typically surface as generated-table inconsistencies or missing mode support elsewhere.

## Test/Build Signals
- Mode-table generation and backend build tests should confirm these modes are recognized.
- C6x vector/fixed-point codegen tests are the practical validation that the declared modes are usable.
