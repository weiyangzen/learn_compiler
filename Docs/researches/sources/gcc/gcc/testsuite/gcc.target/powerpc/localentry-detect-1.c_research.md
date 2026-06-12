# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/localentry-detect-1.c

## Purpose
This file verifies `.localentry` emission under ELFv2. The backend must tag eligible functions correctly based on CPU and PC-relative mode settings.

## Important APIs/Data Structures
`#pragma GCC target`, `DejaGnu scan-assembler directives`

## Control Flow
The file is intentionally linear: it defines a tiny code pattern and relies on the testsuite harness to judge success from compile/assemble/run status plus post-build scans.

## Dependencies
Target gates: `/* { dg-require-effective-target powerpc_elfv2 } */`; `/* { dg-require-effective-target power10_ok } */`. Build options: `/* { dg-options "-O2 -mdejagnu-cpu=power10" } */`.

## Integration Points
Per-function target selection is part of the integration contract here, so the test covers the bridge between front-end attributes/pragmas and PowerPC backend option state. DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler {\.localentry\tlocalentry1,1\M} } } */`; `/* { dg-final { scan-assembler-not {\.localentry\tlocalentry2,1\M} } } */`.
