# Research: sources/gcc/gcc/m2/pge-boot/Gmcrts.h

## Purpose
This header declares a small runtime exception-reporting surface for generated Modula-2 code. It covers fatal case-selection failures and falling off a function without executing a return.

## Important APIs/Data Structures
The public declarations are `CaseException` and `ReturnException`. No wrapper structs or additional types are exported.

## Control Flow
Callers invoke these procedures when a runtime language invariant is violated. The implementation is expected to report and terminate rather than return normally.

## Dependencies
The header uses plain C linkage wrappers and does not depend on other gm2 headers beyond its own include guard setup. It is intentionally minimal.

## Integration Points
Generated code in this subset already references `ReturnException`, so this header is part of the compiler/runtime contract rather than a hand-used utility layer. The implementation lives in `Gmcrts.cc`.

## Risks
The header exposes only two functions, while the implementation also exports `_throw`, so the declared and actual symbol sets are not identical. There is also no typed exception model here; callers are expected to jump directly to fatal reporters.

## Test/Build Signals
The main build concern is matching the symbol names expected by generated code. Runtime tests should validate message formatting and termination semantics through subprocess execution.
