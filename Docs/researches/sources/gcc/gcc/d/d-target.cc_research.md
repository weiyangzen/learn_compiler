# Research: sources/gcc/gcc/d/d-target.cc

## Purpose
This file implements the DMD `Target` interface on top of GCC back-end data. It translates GCC target properties into D front-end ABI decisions, floating-point properties, vector support, C++ mangling behavior, and `__traits(getTargetInfo)` results.

## Important APIs/data structures
- `Target::_init(const Param &)`: populates sizes, alignments, ABI traits, float constants, and target-info handlers.
- `Target::alignsize`, `Target::fieldalign`, `Target::va_listType`: bridge front-end type queries to GCC layout/types.
- `Target::isVectorTypeSupported`, `Target::isVectorOpSupported`: front-end SIMD capability checks.
- `TargetCPP::*`: Itanium C++ mangling, parameter normalization, and derived-class offset policy.
- `Target::getTargetInfo`, `d_add_target_info_handlers`, and `d_target_info_spec`: registry and dispatch for `__traits(getTargetInfo)`.
- `TargetC::contributesToAggregateAlignment`: codifies bit-field alignment behavior.

## Control flow
Initialization starts in `Target::_init`, which reads GCC global type/layout state, populates D built-in target fields, initializes floating-point constants through `define_float_constants`, and registers CPU/OS/language `getTargetInfo` handlers. Query functions then operate as narrow adapters: layout methods ask GCC for alignment or type nodes, vector methods validate shape and hardware support, and `getTargetInfo` linearly scans the accumulated handler table until a handler returns a constant tree that can be rewrapped as a D constant expression.

## Dependencies
- DMD front-end types and symbols from `aggregate.h`, `declaration.h`, `expression.h`, `mtype.h`, `target.h`.
- GCC target/layout infrastructure from `tree.h`, `memmodel.h`, `stor-layout.h`, `target.h`, `calls.h`, `tm.h`.
- D codegen helpers from `d-tree.h` and hook declarations from `d-target.h`.

## Integration points
- Called early enough to initialize `Type::tsize_t`, `Type::tptrdiff_t`, `CTFloat` constants, and target ABI descriptors used throughout semantic analysis and CTFE.
- Feeds `__traits(getTargetInfo)` in the front end, including language-mandated keys like `cppStd` and `objectFormat`.
- Shares responsibility with GCC target hooks via `targetdm`, so OS/CPU hooks can extend or override language defaults.

## Risks
- The implementation depends on GCC global type nodes already being valid; wrong initialization order would corrupt front-end target state.
- Some answers are approximations (`isReturnOnStack`, `preferPassByRef`, `toArgTypes` unimplemented), so code that assumes exact ABI answers may drift from back-end reality.
- `getTargetInfo` is extensible and overrideable; duplicate keys or handlers returning `NULL_TREE` can create target-specific corner cases.

## Test/build signals
- Correct D target bootstrap and successful semantic/codegen of ABI-sensitive features are the main signals.
- Regressions would appear in vector feature checks, `va_list` interoperability, float property constants, mangling mismatches, or `__traits(getTargetInfo)` failures.
