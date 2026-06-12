# Research: sources/gcc/gcc/m2/gm2-gcc/m2statement.def

## Purpose
`m2statement.def` is the Modula-2 definition module for the statement-building layer in `m2statement.cc`.

## Important APIs/data structures
- Imports GCC `location_t` and `tree`, plus `CharStar`, `ADDRESS`, and `BuildUnarySetFunction`.
- Exposes the full procedural surface for:
  - function lifecycle
  - assignments
  - labels/gotos
  - procedure and function calls
  - try/finally and cleanup
  - inline asm
  - set include/exclude operations
  - module initialization functions
  - location bookkeeping and builtin calls
  - copy helpers and set-bit jumps
- There are no local data structures besides foreign type usage; stateful globals like `param_list` are intentionally hidden behind procedures.

## Control flow
- The file itself has no control flow.
- It encodes a staged usage model for callers:
  - build parameter list
  - emit call tree
  - optionally consume `last_function`
  - build statements into the current block/function context
- It also exposes the split function-entry/function-exit protocol required by the implementation.

## Dependencies
- Depends on `m2statement.cc` matching the declared signatures and foreign calling conventions.
- Depends on the broader gm2 type and expression ecosystem because many parameters are GCC `tree` nodes built elsewhere.

## Integration points
- This is the primary Modula-2-facing contract for statement lowering into GCC trees.
- The set-operation procedures show direct cooperation with frontend set semantics and helper modules such as `m2expr`.

## Risks
- The API is stateful but that state is implicit; misuse order cannot be expressed by the interface.
- The definition surface is broad, so drift between this file and the C++ implementation would be costly.
- `BuildUnarySetFunction` is imported but not visibly used in the definition body, suggesting a vestigial or context-driven dependency.

## Test/build signals
- Build signal is successful compilation of Modula-2 code importing `m2statement`.
- Runtime signal is successful lowering of procedures, returns, control flow, and module init code into compilable GCC trees.
