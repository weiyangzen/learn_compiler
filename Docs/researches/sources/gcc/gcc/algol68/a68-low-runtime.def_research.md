# Research: sources/gcc/gcc/algol68/a68-low-runtime.def

## Purpose
This file is the declarative database of Algol 68 runtime entry points used by generated code. It is not executable code by itself; it is included by `a68-low-runtime.cc` to generate declarations lazily.

## Important APIs/Data Structures
The core abstraction is repeated `DEF_A68_RUNTIME(CODE, NAME, TYPE, PARAMS, FLAGS)` entries.
Helper macros `P0` through `P7` encode arity and parameter type tags.
`RT(T1)` maps a logical type token onto the `LCT_*` enum consumed by `a68-low-runtime.cc`.
Entries include fatal-runtime helpers such as `_libga68_derefnil`, bounds-checking helpers, allocation helpers, random-number helpers, and `_libga68_u32_cmp2` for string comparison.

## Control Flow
There is no runtime control flow here.
The file is consumed by macro expansion inside a switch in `a68_get_libcall`, where each definition becomes one case that calls `build_libcall_decl`.

## Dependencies
It depends on the `LCT_*` type enum and `DEF_A68_RUNTIME` macro contract defined by `a68-low-runtime.cc`.
The string names assume corresponding symbols exist in `libga68`.

## Integration Points
Any lowering code that builds runtime calls, such as nil checks, malloc wrappers, array bounds checks, random intrinsics, or string comparison, reaches the runtime through entries declared here.
Changing a signature here changes the compiler/runtime ABI boundary immediately.

## Risks
The file is a single source of truth for runtime signatures, so drift against the real `libga68` implementation is high impact.
Because parameter types are macro-encoded, mistakes are easy to introduce and hard to spot until link time or runtime.

## Test/Build Signals
Compile-time signals come from generated declaration type-checking and successful code generation in callers.
Link-time success against `libga68` is the strongest build signal because every entry names an external runtime symbol.

