# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/declare-variant-7.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite tests `declare variant` trait parsing, variant selection, and call-site rewriting. It uses `declare-variant-7.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `declare`. Local helper/API symbols: `__attribute__`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, and 7 more.

## Control Flow
The file first declares one or more base/variant relationships, then drives them through direct calls, construct-specific call sites, or target regions so GCC must resolve the active implementation. Negative cases keep the flow intentionally shallow and instead rely on parser rejection at the annotated pragma lines.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-mavx2"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. Variant-oriented files link front-end trait parsing with later call resolution and, in dispatch cases, device-pointer or interop argument rewriting.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct. Variant resolution is selector-heavy, so new traits or scoring changes can silently redirect calls unless these tests remain precise.

## Test/Build Signals
`dg-do` directives request `compile { target i?86-*-* x86_64-*-*`. The file encodes 7 expected `dg-error` diagnostics. Build flags of interest: `"-mavx2"`.
