# Research: sources/gcc/gcc/testsuite/gcc.target/mips/memcpy-2.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking block-move or memcpy expansion.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `nomips16`. Defined functions: `__attribute__`.

## Control Flow
The core path calls target builtins directly, so the interesting behavior is builtin expansion rather than source-level algorithm complexity. The file is effectively a single-entry test centered on `__attribute__`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
The dominant risk is backend-output drift: these tests are intentionally tiny, so equivalent code-generation changes can require expectation updates.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "isa_rev<=5 -fdump-rtl-expand"`.
