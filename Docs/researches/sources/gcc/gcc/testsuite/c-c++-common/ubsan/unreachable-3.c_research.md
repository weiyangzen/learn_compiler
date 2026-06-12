# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/unreachable-3.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `unreachable` testcase family and is exercised as a compile unit rather than as production library code.

## Important APIs/data structures
- Defined routines: snic_log_q_error.
- Declared routine surface: ioread32.
- Key types and data carriers: vnic_wq_ctrl, snic.

## Control flow
Execution starts from snic_log_q_error when the harness compiles, runs, or imports this file. Visible control constructs include 1 if, 1 for.

## Dependencies
Forward or external APIs referenced in this file: ioread32. Compiler builtins referenced directly: __builtin___ubsan_handle_builtin_unreachable.

## Integration points
DejaGnu action: compile. Primary harness options: -fsanitize=unreachable -O2 -fno-reorder-blocks -fsanitize-coverage=trace-pc -fdump-tree-optimized. Skip gates: { *-*-*. The file uses 1 `dg-final` checks to integrate with dump scanning or post-run output validation. The test contract is encoded inline in `unreachable-3.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Optimization-sensitive expectations can move when folding, inlining, or late simplification changes the shape of the code under test. Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text. Direct builtin use couples the testcase to exact front-end lowering and builtin semantics rather than just source-level behavior.

## Test/build signals
Build/test signals visible in the file: 22 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-skip-if markers, 1 dg-final markers, 1 function bodies.
