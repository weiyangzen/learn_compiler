# Research: sources/gcc/gcc/m2/gm2-gcc/m2options.h

## Purpose
`m2options.h` is the front-end option surface for gm2. It exposes setters, getters, and finalization hooks for language dialect selection, runtime checks, preprocessing, scaffolding, dependency generation, dumping, debug tracing, path configuration, and platform-specific toggles.

## Important APIs/data structures
- Dialect and semantics toggles:
  - `SetISO`, `SetPIM`, `SetPIM2/3/4`
  - `SetPositiveModFloor`, `GetPositiveModFloor`
  - `SetStrictTypeChecking`, `SetStrictTypeAssignment`, `SetStrictTypeReason`
- Runtime-check switches:
  - whole/float value checks,
  - nil/index/range/return/case checks,
  - uninitialized/unused checks,
  - exceptions and style/pedantic controls.
- Build and output controls:
  - preprocessing-only and cpp integration,
  - save-temps, dump-dir, dump filenames, dump filters,
  - dependency-generation flags (`-M`, `-MM`, `-MD`, `-MMD`, `-MF`, `-MT`, `-MQ`, `-MP`),
  - scaffold/static/shared/module-list options.
- Source-location and reporting controls:
  - `SetForcedLocation`, `OverrideLocation`
  - statistics, time report, mem report, quiet flags.
- Path/program configuration:
  - search path, file extensions, C preprocessor program/args, prefix/path names, object/dependency targets.
- Includes `input.h`, showing that option state can directly influence `location_t` handling.

## Control flow
- The header itself has no logic, but the API implies a compiler-driver lifecycle:
  1. parse and set many individual flags,
  2. optionally record forced locations and CPP arguments,
  3. call `M2Options_FinaliseOptions`,
  4. query getters during semantic lowering and diagnostics.
- The presence of both setters and getters for many semantics-critical options explains why modules like `m2expr.cc` and `m2linemap.cc` branch directly on `M2Options_*`.

## Dependencies
- Depends on GCC `input.h` for `location_t`.
- Intended implementation is in `M2Options.mod` according to the header comment, so this header bridges C/C++ code to a Modula-2-owned option subsystem.

## Integration points
- This header is the semantic configuration backbone for gm2. Modules such as `m2expr.cc` query it to select division/modulus rules and runtime-check insertion.
- `m2linemap.cc` queries it to suppress source coordinate lookup in CPP mode.
- Driver, parser, semantic, dumping, and dependency-generation code all likely include it.

## Risks
- The API is extremely broad and flat, making it easy for unrelated concerns to accumulate without structure.
- There is a duplicate declaration of `M2Options_SetDebugFunctionLineNumbers`.
- Several setters return `bool` or `int` while most are `void`; without the implementation in scope, callers must know which setters signal validation failures.
- Because semantics-critical behavior is distributed across getters, option interactions can become hard to audit.

## Test/build signals
- No tests or implementation in this file.
- Build signal is cross-language linkage: the implementation reportedly lives in `M2Options.mod`, so both C/C++ and Modula-2 sides must agree on symbol names and calling conventions.
- High-value regression coverage would focus on semantic getters used by codegen (`GetISO`, `GetPIM4`, `GetPositiveModFloor`, `GetWholeValueCheck`, `GetFloatValueCheck`, `GetCpp`).
