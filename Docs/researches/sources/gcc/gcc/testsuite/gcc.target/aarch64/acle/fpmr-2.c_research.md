# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/fpmr-2.c

## Purpose
This file checks how FP8 intrinsics drive `fpmr` reads/writes in optimized code. The tests are about minimizing redundant state writes, keeping loop placement sane, and avoiding register-spill side effects.

## Important APIs/Data Structures
Named functions visible in the file include foo. The relevant public header surface is arm_neon.h.

## Control Flow
These tests wrap FP8 NEON intrinsics in straight-line code or counted loops so GCC has to decide where to materialize `fpmr` state changes. Variants with literal modes, variable modes, branches, and loops reveal whether redundant writes are eliminated or misplaced.

## Dependencies
Compiler-provided or system headers referenced directly are arm_neon.h.

## Integration Points
Integration is through target headers, target options, and assembler/body scanning. The source usually exists only to make one intrinsic or sysreg path visible to the backend matcher. Observed harness directives include dg-do compile , dg-options "-O1 -march=armv8-a+fp8fma -moverride=tune=cheap_fpmr_write" .

## Risks
Assembly regexes and body matchers are intentionally strict, so benign scheduling or mnemonic-selection changes can break the test even when semantics remain correct.

## Test/Build Signals
Primary harness action: dg-do compile . Notable build options: dg-options "-O1 -march=armv8-a+fp8fma -moverride=tune=cheap_fpmr_write" . Assembler shape is part of the acceptance signal, so this test is exercising backend emission details rather than just successful compilation.
