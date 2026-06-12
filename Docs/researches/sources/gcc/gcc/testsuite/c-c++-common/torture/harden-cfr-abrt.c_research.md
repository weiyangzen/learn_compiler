# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/harden-cfr-abrt.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets hardening-oriented control-flow or conditional-branch instrumentation decisions.

## Important APIs/Data Structures
- Locally defined functions: `f`, `g`.
- Compiler builtins exercised directly: `__builtin_abort`, `__builtin_trap`.

## Control Flow
- Local function flow summary: `f`: if x1; aborts on mismatch; calls `__builtin_abort`. `g`: aborts on mismatch; calls `__builtin_abort`.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fharden-control-flow-redundancy -fdump-tree-hardcfr -ffat-lto-objects"`; `dg-final { scan-tree-dump-times "__hardcfr_check" 2 "hardcfr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 1 "hardcfr"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-tree-dump-times "__hardcfr_check" 2 "hardcfr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 1 "hardcfr"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fharden-control-flow-redundancy -fdump-tree-hardcfr -ffat-lto-objects"`.
- Post-build checks: `dg-final { scan-tree-dump-times "__hardcfr_check" 2 "hardcfr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 1 "hardcfr"`.
