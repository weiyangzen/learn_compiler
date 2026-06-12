# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/harden-cfr-notail.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets hardening-oriented control-flow or conditional-branch instrumentation decisions.
- Most of the effective test logic is delegated through preprocessor inclusion rather than local executable code.

## Important APIs/Data Structures
- Compiler builtins exercised directly: `__builtin_trap`.

## Control Flow
- Control flow is mostly preprocessor-driven: the translation unit sets directives/macros and then includes other source fragments.

## Dependencies
- Local includes: `harden-cfr-tail.c` (also listed).

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fharden-control-flow-redundancy -fno-hardcfr-check-exceptions -fno-hardcfr-check-returning-calls -fdump-tree-hardcfr -ffat-lto-objects"`; `dg-final { scan-tree-dump-times "__builtin_trap" 5 "hardcfr"`; `dg-final { scan-tree-dump-times "Inserting inline check before stmt" 0 "hardcfr"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-tree-dump-times "__builtin_trap" 5 "hardcfr"`; `dg-final { scan-tree-dump-times "Inserting inline check before stmt" 0 "hardcfr"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fharden-control-flow-redundancy -fno-hardcfr-check-exceptions -fno-hardcfr-check-returning-calls -fdump-tree-hardcfr -ffat-lto-objects"`.
- Post-build checks: `dg-final { scan-tree-dump-times "__builtin_trap" 5 "hardcfr"`; `dg-final { scan-tree-dump-times "Inserting inline check before stmt" 0 "hardcfr"`.
