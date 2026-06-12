# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/harden-cfr-noret.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets hardening-oriented control-flow or conditional-branch instrumentation decisions.

## Important APIs/Data Structures
- Locally defined functions: `f`, `__attribute__`, `h2`.
- Preprocessor macros: `ATTR_NOTHROW_OPT`.
- Compiler builtins exercised directly: `__builtin_trap`.
- Attributes appear in the source, including `__nothrow__`, `__noreturn__`, `__noinline__, __noclone__`.

## Control Flow
- Local function flow summary: `f`: if x1; calls `g`. `__attribute__`: calls `h`, `g`. `h2`: if x1; calls `h`.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fharden-control-flow-redundancy -fhardcfr-check-noreturn-calls=always -fdump-tree-hardcfr -ffat-lto-objects"`; `dg-final { scan-tree-dump-times "hardcfr_check" 2 "hardcfr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 2 "hardcfr"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-tree-dump-times "hardcfr_check" 2 "hardcfr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 2 "hardcfr"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fharden-control-flow-redundancy -fhardcfr-check-noreturn-calls=always -fdump-tree-hardcfr -ffat-lto-objects"`.
- Post-build checks: `dg-final { scan-tree-dump-times "hardcfr_check" 2 "hardcfr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 2 "hardcfr"`.
