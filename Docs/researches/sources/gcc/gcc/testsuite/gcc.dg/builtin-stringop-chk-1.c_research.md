# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-stringop-chk-1.c

## Purpose
Stresses fortified string and memory builtins, especially how GCC computes destination bounds and emits compile-time overflow diagnostics. File banner: Test whether buffer overflow warnings for __*_chk builtins are emitted properly.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_va_end`, `__builtin_va_list`, `__builtin_va_start`. Locally defined functions that encode the testcase: `test`, `test2`. Key macros: `va_list`, `va_start`, `va_end`. Important types or aggregates: `l`, `struct T`.

## Control Flow
Control flow is organized through helper routines such as `test`, `test2` that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
Source-level dependencies are `"../gcc.c-torture/execute/builtins/chk.h"`. DejaGnu drives it with option sets such as `-O2 -Wno-format -std=gnu99 -ftrack-macro-expansion=0 -fno-tree-dse`. The shared `chk.h` support header supplies fortified wrappers and runtime helpers used across `_chk` overflow tests.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_va_end`, `__builtin_va_list`, `__builtin_va_start`. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift. The embedded skip logic documents at least one known target exception, which means portability is already constrained.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -Wno-format -std=gnu99 -ftrack-macro-expansion=0 -fno-tree-dse`. Inline expectations record 24 warnings, 0 errors, 0 final scans, and 1 skip directives. 24 expected warning annotations, 0 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.
