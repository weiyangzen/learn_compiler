# Research: sources/gcc/gcc/m2/gm2-gcc/m2except.def

## Purpose
`m2except.def` is the Modula-2 definition-module contract for gm2 exception-tree construction. It exposes the minimal operations needed by Modula-2-side code to initialize EH support and emit throw/try/catch structures.

## Important APIs/data structures
- Declares:
  - `InitExceptions`
  - `BuildThrow`
  - `BuildTryBegin`
  - `BuildTryEnd`
  - `BuildCatchBegin`
  - `BuildCatchEnd`
- Uses only `location_t` and `tree`, reflecting that all real state lives in the C++ implementation.

## Control flow
- No executable flow exists here.
- The documented calling sequence is clear: initialize EH support, begin try, end try, begin catch, end catch.

## Dependencies
- Imports `location_t` and `tree` from `gcctypes`.
- Uses `FOR "C"` binding to reach the implementation in `m2except.cc`.

## Integration points
- Consumed by Modula-2 front-end modules that lower language exception constructs into GCC trees.
- Couples directly to the runtime-facing implementation and therefore indirectly to the C++ EH ABI.

## Risks
- The interface abstracts away critical initialization ordering; misuse from Modula-2 code will not be visible here but can break the implementation.
- Because all exception payloads are typed as raw `tree`, the `.def` file does not convey the implementation’s visible restriction to integer-style EH metadata.

## Test/build signals
- No tests in this file.
- Build sensitivity is mostly interface synchronization with `m2except.h` and the exported C symbol names.
