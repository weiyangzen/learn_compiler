# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10_2-vmovd-2.c

## Purpose
Acts as a wrapper that reuses `avx10-helper.h` under AVX2/AVX10.2-specific DejaGNU options so an existing test body is exercised with this file's target settings.

## Important APIs/Data Structures
Defined functions: TEST. Key intrinsics or builtin entry points: _mm_set_epi32. Important types/macros visible in this file: AVX10_2, AVX10_SCALAR. File-scope data used by the test: static void, union128i_d u1, s1, int e1[4] = {0}, e1[0] = s1.a[0].

## Control Flow
This file mostly delegates control flow to an included `.c` source while changing DejaGNU options or local preprocessor hooks such as `CHECK_H`, `TEST`, or target macros. The included implementation provides the actual loops, checks, and `abort()` conditions.

## Dependencies
Headers or reused sources: avx10-helper.h, avx10_2-vmovd-1.c. Target/build options are driven by DejaGNU directives such as `dg-options "-O2 -march=x86-64-v3 -mavx10.2" `. Execution is gated by effective-target checks: dg-require-effective-target avx10_2 .

## Integration Points
Local integration points include avx10-helper.h, avx10_2-vmovd-1.c, which connect this file to GCC testsuite helpers, companion wrappers, or reused test bodies. The source also integrates directly with the x86 intrinsic interface through calls such as _mm_set_epi32.

## Risks
The main risk is regression drift between the expected narrow code pattern in the file and the backend implementation GCC currently chooses.

## Test/Build Signals
- `dg-do run `
- `dg-options "-O2 -march=x86-64-v3 -mavx10.2" `
- `dg-require-effective-target avx10_2 `
