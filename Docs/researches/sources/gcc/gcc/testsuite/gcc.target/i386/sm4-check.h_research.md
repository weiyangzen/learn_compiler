# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sm4-check.h

## Purpose
This header is the shared runtime harness and scalar reference library for SM4 intrinsic tests across 128-bit, 256-bit, and optional AVX10.2 512-bit vector widths.

## Important APIs/Data Structures
Important pieces are `union32ui_ub`, the global `sbox[256]`, helpers `rol32`, `sbox_byte`, `lower_t`, `l_key`, `l_rnds`, and the macros `SM4_FUNC`, `SM4_AVX_SIMULATE`, and `SM4_AVX10_SIMULATE`. It also relies on `m512-check.h` for vector unions and comparison helpers.

## Control Flow
Including source files define either `sm4_test` or `sm4_avx10_test`, plus one instantiation of `SM4_FUNC(name)` that generates scalar reference functions for `key` or `rnds`. `main` checks `__builtin_cpu_supports("sm4")` and optionally `avx10.2`, then calls `do_test`, which dispatches to the included test entry. The simulation macros build concrete vectors, invoke the corresponding intrinsic, compute the scalar reference lane by lane, and abort on mismatch.

## Dependencies
The header includes `<stdlib.h>` and `m512-check.h`, assumes intrinsic headers are available from the includer, and relies on the CPU feature builtin.

## Integration Points
It is the core integration layer for `sm4key4-2.c`, `sm4key4-avx10_2-2.c`, `sm4rnds4-2.c`, and `sm4rnds4-avx10_2-2.c`. One shared reference implementation supports all four semantic tests.

## Risks
Because this header carries both the scalar model and the execution harness, any defect propagates to every SM4 runtime test. The large macro bodies are also maintenance-heavy and can obscure control flow.

## Test/Build Signals
Success is host-gated execution with no aborts after comparing intrinsic results to scalar references at the active vector width.
