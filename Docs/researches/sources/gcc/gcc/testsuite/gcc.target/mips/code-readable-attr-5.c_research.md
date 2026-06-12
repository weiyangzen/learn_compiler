# Research: sources/gcc/gcc/testsuite/gcc.target/mips/code-readable-attr-5.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking `code_readable` attribute lowering and constant materialization.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `code_readable ("magic"`; `code_readable (1`. Defined functions: `__attribute__`.

## Control Flow
The file is effectively a single-entry test centered on `__attribute__`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior.

## Risks
The dominant risk is backend-output drift: these tests are intentionally tiny, so equivalent code-generation changes can require expectation updates.

## Test/Build Signals
Option surface: `dg-options "(-mips16) isa_rev<=5"`. Diagnostic oracle: the file expects specific frontend/backend diagnostics at marked locations.
