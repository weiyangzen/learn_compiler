# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fusion2.c

## Purpose
This is a code-generation test for pre-POWER10 fusion opportunities. It builds simple load patterns that should be recognized as fused address/load sequences by the PowerPC scheduler and combiner.

## Important APIs/Data Structures
`DejaGnu scan-assembler directives`, `vector double`

## Control Flow
The file is intentionally linear: it defines a tiny code pattern and relies on the testsuite harness to judge success from compile/assemble/run status plus post-build scans.

## Dependencies
Target gates: `/* { dg-require-effective-target powerpc_vsx } */`. Build options: `/* { dg-options "-mdejagnu-cpu=power7 -mdejagnu-tune=power8 -O3" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions. Endianness-sensitive layouts make the test vulnerable to lane-order misunderstandings or backend endian fixes.

## Test/Build Signals
Mode: `/* { dg-do compile { target { powerpc*-*-* } } } */`. Post-build checks: `/* { dg-final { scan-assembler-times "vector load fusion" 1 } } */`.
