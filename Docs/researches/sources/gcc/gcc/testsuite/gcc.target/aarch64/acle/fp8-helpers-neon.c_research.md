# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/fp8-helpers-neon.c

## Purpose
This file validates the compile-time helper layer that accompanies the FP8 ACLE support. The helpers are expected to be visible through the public headers and to build the correct packed FPMR control values.

## Important APIs/Data Structures
Named functions visible in the file include test_prepare_fpmr_sysreg. Preprocessor hooks/macros used here include _S_EQ. The relevant public header surface is arm_neon.h.

## Control Flow
There is no runtime behavior to validate. The body consists of `_Static_assert` checks that fold helper calls at compile time, so success means the header-level bitfield constructors produced the expected constants.

## Dependencies
Compiler-provided or system headers referenced directly are arm_neon.h.

## Integration Points
Integration is through target headers, target options, and assembler/body scanning. The source usually exists only to make one intrinsic or sysreg path visible to the backend matcher. Observed harness directives include dg-do compile , dg-options "-std=c90 -pedantic-errors -O1 -march=armv8-a" .

## Risks
Assembly regexes and body matchers are intentionally strict, so benign scheduling or mnemonic-selection changes can break the test even when semantics remain correct.

## Test/Build Signals
Primary harness action: dg-do compile . Notable build options: dg-options "-std=c90 -pedantic-errors -O1 -march=armv8-a" .
