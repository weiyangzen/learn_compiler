# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/harden-cfr.c

## Purpose
- Exercises runtime behavior under the GCC testsuite harness.
- The file targets hardening-oriented control-flow or conditional-branch instrumentation decisions.

## Important APIs/Data Structures
- Locally defined functions: `f`, `g`, `h`, `main`.
- Compiler builtins exercised directly: `__builtin_abort`, `__builtin_exit`, `__builtin_trap`.

## Control Flow
- Local function flow summary: `f`: if x1. `g`: switch x1. `h`: mostly straight-line expressions/returns. `main`: if x1; aborts on mismatch; terminates via `exit`; calls `f`, `g`, `h`.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do run`; `dg-options "-fharden-control-flow-redundancy -fdump-tree-hardcfr --param hardcfr-max-blocks=9 --param hardcfr-max-inline-blocks=5 -ffat-lto-objects"`; `dg-warning "has more than 9 blocks, the requested maximum"`; `dg-final { scan-tree-dump-times "__builtin_trap" 1 "hardcfr"`; `dg-final { scan-tree-dump-times "__hardcfr_check" 3 "hardcfr"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-tree-dump-times "__builtin_trap" 1 "hardcfr"`; `dg-final { scan-tree-dump-times "__hardcfr_check" 3 "hardcfr"`.
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-warning "has more than 9 blocks, the requested maximum"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.

## Test/Build Signals
- Declared test action: `run`.
- Option signals: `dg-options "-fharden-control-flow-redundancy -fdump-tree-hardcfr --param hardcfr-max-blocks=9 --param hardcfr-max-inline-blocks=5 -ffat-lto-objects"`.
- Post-build checks: `dg-final { scan-tree-dump-times "__builtin_trap" 1 "hardcfr"`; `dg-final { scan-tree-dump-times "__hardcfr_check" 3 "hardcfr"`.
