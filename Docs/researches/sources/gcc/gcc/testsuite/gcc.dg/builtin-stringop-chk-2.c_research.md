# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-stringop-chk-2.c

## Purpose
Stresses fortified string and memory builtins, especially how GCC computes destination bounds and emits compile-time overflow diagnostics. File banner: This file was miscompiled by an earlier version of the object size checking patch. Object size in one of the memcpy calls was incorrectly determined to be 0 while it should be (size_t) -1 (== unknown).

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_object_size`. Locally defined functions that encode the testcase: `foo`, `baz`. Important types or aggregates: `struct A`.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
Source-level dependencies are `"../gcc.c-torture/execute/builtins/chk.h"`. DejaGnu drives it with option sets such as `-O2 -ftrack-macro-expansion=0`. The shared `chk.h` support header supplies fortified wrappers and runtime helpers used across `_chk` overflow tests.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_object_size`. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -ftrack-macro-expansion=0`. Inline expectations record 1 warnings, 0 errors, 0 final scans, and 0 skip directives. 1 expected warning annotations, 0 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.
