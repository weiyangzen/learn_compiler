# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-3d-1.c

## Purpose
Acts as a runtime regression test for the MIPS backend, verifying MIPS-3D builtin semantics at runtime.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `vector_size(8`. Defined functions: `main`. Key file-scope objects or value carriers: `little_endian`, `d`, `f6`, `d9`, `ps6`, `endianness_test`, `ll`, `i`, `f1`, `f3`, `f5`, `d1`. System/library headers: `stdlib.h`, `stdio.h`.

## Control Flow
Conditional branches are present, often to force a target-specific compare/branch or bit-test sequence. Runtime validation is fail-fast: results are checked immediately with `abort` or `assert`, so any semantic mismatch stops the test at once. The core path calls target builtins directly, so the interesting behavior is builtin expansion rather than source-level algorithm complexity. The file is effectively a single-entry test centered on `main`.

## Dependencies
System/library dependencies: `stdlib.h`, `stdio.h`. Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, a functioning target C library.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The integration point is target runtime behavior observed through return codes, `abort`, or `assert`.

## Risks
Runtime tests can fail because environment or ABI issues as well as compiler bugs, especially with floating point, endianness, or library availability in play. ISA-extension tests require matching toolchain support and target configuration; otherwise they may skip or fail for setup reasons rather than backend logic.

## Test/Build Signals
Execution mode: `dg-do run`. Option surface: `dg-options "-mips3d forbid_cpu=octeon.* (REQUIRES_STDLIB)"`. Runtime oracle: mismatch triggers `abort`/`assert`; success is silent or prints a minimal confirmation string.
