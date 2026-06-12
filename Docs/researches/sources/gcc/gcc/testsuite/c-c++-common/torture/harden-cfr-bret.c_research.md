# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/harden-cfr-bret.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets hardening-oriented control-flow or conditional-branch instrumentation decisions.

## Important APIs/Data Structures
- Locally defined functions: `f`, `g`.
- Compiler builtins exercised directly: `__builtin_return`, `__builtin_apply`, `__builtin_apply_args`, `__builtin_trap`.

## Control Flow
- Local function flow summary: `f`: if x1; calls `__builtin_return`, `__builtin_apply`, `__builtin_apply_args`. `g`: calls `__builtin_return`, `__builtin_apply`, `__builtin_apply_args`.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target untyped_assembly`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fharden-control-flow-redundancy -fno-exceptions -fdump-tree-hardcfr -ffat-lto-objects"`; `dg-require-effective-target untyped_assembly`; `dg-final { scan-tree-dump-times "__hardcfr_check" 2 "hardcfr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 1 "hardcfr"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-tree-dump-times "__hardcfr_check" 2 "hardcfr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 1 "hardcfr"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fharden-control-flow-redundancy -fno-exceptions -fdump-tree-hardcfr -ffat-lto-objects"`.
- Post-build checks: `dg-final { scan-tree-dump-times "__hardcfr_check" 2 "hardcfr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 1 "hardcfr"`.
- Environment gating: `dg-require-effective-target untyped_assembly`.
