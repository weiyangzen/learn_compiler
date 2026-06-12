# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/harden-cfr-tail.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets hardening-oriented control-flow or conditional-branch instrumentation decisions.

## Important APIs/Data Structures
- Locally defined functions: `f1`, `f2`, `f3`, `f4`, `f5`.
- Compiler builtins exercised directly: `__builtin_trap`.

## Control Flow
- Local function flow summary: `f1`: calls `g`. `f2`: calls `g2`. `f3`: calls `g`. `f4`: if x1; calls `g2`. `f5`: calls `g`.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fharden-control-flow-redundancy -fhardcfr-check-returning-calls -fno-hardcfr-check-exceptions -fdump-tree-hardcfr -ffat-lto-objects -Wno-return-type"`; `dg-final { scan-tree-dump-times "hardcfr_check" 2 "hardcfr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 4 "hardcfr"`; `dg-final { scan-tree-dump-times "Inserting inline check before stmt" 3 "hardcfr"`; `dg-final { scan-tree-dump-times "Inserting out-of-line check before stmt" 1 "hardcfr"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-tree-dump-times "hardcfr_check" 2 "hardcfr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 4 "hardcfr"`; `dg-final { scan-tree-dump-times "Inserting inline check before stmt" 3 "hardcfr"`; `dg-final { scan-tree-dump-times "Inserting out-of-line check before stmt" 1 "hardcfr"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fharden-control-flow-redundancy -fhardcfr-check-returning-calls -fno-hardcfr-check-exceptions -fdump-tree-hardcfr -ffat-lto-objects -Wno-return-type"`.
- Post-build checks: `dg-final { scan-tree-dump-times "hardcfr_check" 2 "hardcfr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 4 "hardcfr"`; `dg-final { scan-tree-dump-times "Inserting inline check before stmt" 3 "hardcfr"`; `dg-final { scan-tree-dump-times "Inserting out-of-line check before stmt" 1 "hardcfr"`.
