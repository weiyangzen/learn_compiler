# Research: sources/gcc/gcc/d/dmd/compiler.h

## Purpose
This header publishes the front-end-facing interface for compiler-specific callbacks and import handling that the back-end integration layer provides.

## Important APIs/data structures
- Global state:
  - `includeImports`
  - `includeModulePatterns`
  - `compiledImports`
- `struct Compiler`
  - `static Expression *paintAsType(UnionExp *, Expression *, Type *)`
  - `static bool onImport(Module *)`
  - `static void onParseModule(Module *)`

## Control flow
The file is declarative. It exposes hooks the front end can call when importing modules, parsing modules, or performing CTFE cross-compilation reinterpretation through `paintAsType`.

## Dependencies
- `root/array.h`, `root/bitarray.h`
- Forward declarations for `Expression`, `Module`, `Type`, `Scope`, and `UnionExp`.

## Integration points
- Back-end glue code implements these callbacks to decide import inclusion policy and module-level side effects after parsing.
- CTFE/type-painting logic uses `paintAsType` to reinterpret values across target boundaries.

## Risks
- The interface is small but global-state heavy; import filtering bugs can cause silent under- or over-inclusion of modules.
- `paintAsType` is correctness-sensitive for CTFE on cross targets.

## Test/build signals
- Signals include correct import-selection behavior and successful module parsing hooks.
- CTFE/cross-compilation regressions can manifest as wrong constant values or import graph differences.
