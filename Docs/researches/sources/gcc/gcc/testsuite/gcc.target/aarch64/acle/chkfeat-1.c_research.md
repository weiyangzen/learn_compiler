# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/chkfeat-1.c

## Purpose
This file checks lowering of the ACLE `__chkfeat` intrinsic into the dedicated architectural sequence. The test focuses on exact instruction selection and return shaping.

## Important APIs/Data Structures
Named functions visible in the file include test_chkfeat. The relevant public header surface is arm_acle.h.

## Control Flow
The file wraps a single builtin call in one function body. The check-function-bodies directive then treats that body as the full control-flow artifact to verify.

## Dependencies
Compiler-provided or system headers referenced directly are arm_acle.h.

## Integration Points
Integration is through target headers, target options, and assembler/body scanning. The source usually exists only to make one intrinsic or sysreg path visible to the backend matcher. Observed harness directives include dg-do compile , dg-options "-O1" .

## Risks
Assembly regexes and body matchers are intentionally strict, so benign scheduling or mnemonic-selection changes can break the test even when semantics remain correct.

## Test/Build Signals
Primary harness action: dg-do compile . Notable build options: dg-options "-O1" . Assembler shape is part of the acceptance signal, so this test is exercising backend emission details rather than just successful compilation.
