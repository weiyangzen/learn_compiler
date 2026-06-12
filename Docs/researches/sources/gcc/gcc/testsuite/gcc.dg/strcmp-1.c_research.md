# Research: sources/gcc/gcc/testsuite/gcc.dg/strcmp-1.c

## Purpose
Large runtime matrix for builtin `strcmp` expansion across string lengths, alignments, and near-page-boundary addresses.

## Important APIs/Data Structures
Local helpers/functions under test: `DEF_TEST`. Headers used directly in the file: `stdio.h`, `stdlib.h`, `string.h`. Key macros or compile-time helpers: `RUN_TEST`, `DEF_TEST`.

## Control Flow
Execution path: the harness compiles and runs the file, and success is determined by returning normally while any mismatch calls `abort`/`__builtin_abort` or intentionally triggers a protected failure path. Macro-expanded test functions iterate over mismatch positions and alignments, then repeat the checks near page boundaries to stress optimized compare expansions.

## Dependencies
Source-level dependencies are limited to `stdio.h`, `stdlib.h`, `string.h`. Target gating matters: /* { dg-require-effective-target ptr32plus } */ The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2" } */

## Integration Points
Primary integration point: the compiler subsystem named by the DG options and expected diagnostics in this file.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout. Runtime checks are minimal and focused, so a failure usually identifies a precise regression but not necessarily the pass that introduced it.

## Test/Build Signals
Key directives: /* { dg-do run } */ /* { dg-options "-O2" } */ /* { dg-require-effective-target ptr32plus } */ Runtime success is encoded as the absence of abort calls after the helper sequence runs.
