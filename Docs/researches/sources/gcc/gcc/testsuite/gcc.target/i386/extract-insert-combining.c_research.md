# Research: sources/gcc/gcc/testsuite/gcc.target/i386/extract-insert-combining.c

## Purpose
This is a compile-only x86 code-generation regression test. Its main purpose is to pin down emitted instructions, function-body shape, or other backend-visible output for the specific construct in `extract-insert-combining.c`.

## Important APIs/Data Structures
- Functions defined: `main`
- Builtins/intrinsics touched: `_mm_insert_epi32`, `_mm_add_epi32`, `_mm_extract_epi32`
- Included files: `immintrin.h`

## Control Flow
The file exposes a normal test-driver flow rooted at `main`, which sequences helper calls `_mm_insert_epi32`, `_mm_add_epi32`, `_mm_extract_epi32` before returning success or triggering a failure path.

## Dependencies
- Headers/templates: `immintrin.h`
- Compiler options: `-msse4.2 -O3`
- Target gating: `/* { dg-final { scan-assembler-not {(?n)mov.*(%rsp)} { target { ! ia32 } } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times`, `scan-assembler-not` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `_mm_insert_epi32`, `_mm_add_epi32`, `_mm_extract_epi32`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-msse4.2 -O3`
- Final checks: `/* { dg-final { scan-assembler-times "(?:vmovd|movd)\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]" 3 } } */`; `/* { dg-final { scan-assembler-times "(?:vpaddd|paddd)\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]" 2 } } */`; `/* { dg-final { scan-assembler-times "(?:vpinsrd|pinsrd)\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]" 1 } } */`; `/* { dg-final { scan-assembler-not "vmovss" } } */`
