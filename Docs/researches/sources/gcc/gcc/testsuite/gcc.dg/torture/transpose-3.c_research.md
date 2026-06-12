# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/transpose-3.c

## Purpose
This file is a GCC testsuite loop-optimization regression for `transpose-3.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. It focuses on loop-shape transforms and whether the optimizer can rearrange iteration structure while preserving semantics. The visible entrypoints or helper routines are main, mem_init. Scenario-shaping compiler options include -fwhole-program.

## Important APIs/data structures
- Functions declared or defined in the file: main, mem_init.
- File-scope objects or declaration anchors: ARCHnodes, ARCHnodes1, vel.

## Control flow
Execution pressure flows through main, mem_init. Visible statement structure includes 2 `if`, 13 `for`, 1 `return`. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Direct header dependencies: <stdio.h>, <stdlib.h>, <math.h>, <string.h>. Compiler configuration dependencies are selected with -fwhole-program. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg/torture` harness plus the passes exercised by the source pattern.

## Integration points
`dg-do` contributes run. `dg-options` contributes -fwhole-program. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/transpose-3.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
The main risk is regression drift in the exact historical corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 100 source lines, 1923 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), header/include coupling.
