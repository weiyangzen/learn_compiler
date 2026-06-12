# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fusion-p10-stst.c

## Purpose
This file stress-tests POWER10 fusion opportunities by generating many compare, logical, or store patterns and then matching the backend's `-dp` annotated assembly names. The objective is to catch missed or regressed fused-form selection.

## Important APIs/Data Structures
`DejaGnu scan-assembler directives`, `fuse_stw`, `fuse_std`, `fuse_stfd`

## Control Flow
The test is organized as small one-purpose entry points (`fuse_stw`, `fuse_std`, `fuse_stfd`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Build options: `/* { dg-options "-mdejagnu-cpu=power10 -O2" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-assembler-times {stw 4,4\(3\)\n\tstw 6,8\(3\)} 1 { target lp64 } } } */`; `/* { dg-final { scan-assembler-times {stw 4,4\(3\)\n\tstw 6,8\(3\)} 2 { target ilp32 } } } */`; `/* { dg-final { scan-assembler-times {std 4,8\(3\)\n\tstd 6,16\(3\)} 1 { target lp64 } } } */`; `/* { dg-final { scan-assembler-times {stfd 1,8\(3\)\n\tstfd 3,16\(3\)} 1 } } */`.
