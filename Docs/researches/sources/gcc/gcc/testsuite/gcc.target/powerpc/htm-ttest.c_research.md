# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/htm-ttest.c

## Purpose
This file validates PowerPC hardware transactional memory support, either by compiling HTM builtins/intrinsics to the expected instructions or by running a small behavioral check against HTM status encodings.

## Important APIs/Data Structures
`__builtin_ttest`, `DejaGnu scan-assembler directives`, `ttest`

## Control Flow
The test is organized as small one-purpose entry points (`ttest`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Headers: `#include <htmintrin.h>`. Target gates: `/* { dg-require-effective-target powerpc_htm_ok } */`. Build options: `/* { dg-options "-O2 -mhtm" } */`.

## Integration Points
The test also integrates with GCC's HTM intrinsic headers, covering both the GNU builtin surface and the XL-compatibility wrapper layer where applicable. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change.

## Test/Build Signals
Mode: `/* { dg-do compile { target { powerpc*-*-* } } } */`. Post-build checks: `/* { dg-final { scan-assembler "rlwinm r?\[0-9\]+,r?\[0-9\]+,3,30,31" { target { ilp32 } } } } */`; `/* { dg-final { scan-assembler "rldicl r?\[0-9\]+,r?\[0-9\]+,35,62" { target { lp64 } } } } */`.
