# Research: sources/gcc/gcc/testsuite/gcc.dg/store-motion-fgcse-sm.c

## Purpose
Verifies that RTL store motion, not loop-invariant motion, hoists the loop-carried store pattern after tree PRE has normalized the load side.

## Important APIs/Data Structures
Local helpers/functions under test: `__attribute__`, `main`. Headers used directly in the file: `stdlib.h`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: the harness compiles and runs the file, and success is determined by returning normally while any mismatch calls `abort`/`__builtin_abort` or intentionally triggers a protected failure path. `main` drives the scenario directly, usually by preparing small inputs, invoking one or more helpers, and checking postconditions. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
Source-level dependencies are limited to `stdlib.h`. The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -ftree-pre -fno-tree-loop-im -fgcse-sm -fdump-rtl-store_motion" } */

## Integration Points
Primary integration point: the compiler subsystem named by the DG options and expected diagnostics in this file.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Runtime checks are minimal and focused, so a failure usually identifies a precise regression but not necessarily the pass that introduced it.

## Test/Build Signals
Key directives: /* { dg-do run } */ /* { dg-options "-O2 -ftree-pre -fno-tree-loop-im -fgcse-sm -fdump-rtl-store_motion" } */ /* { dg-final { scan-rtl-dump "STORE_MOTION of f, .* basic blocks, 1 insns deleted, 1 insns created" "store_motion" } } */ Runtime success is encoded as the absence of abort calls after the helper sequence runs.
