# Research: sources/gcc/gcc/testsuite/gcc.target/mips/branch-14.c

## Purpose
Acts as a runtime regression test for the MIPS backend, checking branch selection or branch-distance handling; reusing local scaffolding from `sources/gcc/gcc/testsuite/gcc.target/mips/branch-helper.h`.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `noinline`. Defined functions: `__attribute__`, `main`. Key file-scope objects or value carriers: `OCCUPY_0x1fff8`, `x`, `y`, `return`. Shared local includes: `sources/gcc/gcc/testsuite/gcc.target/mips/branch-helper.h`.

## Control Flow
Conditional branches are present, often to force a target-specific compare/branch or bit-test sequence. The core path calls target builtins directly, so the interesting behavior is builtin expansion rather than source-level algorithm complexity. Control is split across a small helper set: `__attribute__`, `main`.

## Dependencies
Local dependencies: `sources/gcc/gcc/testsuite/gcc.target/mips/branch-helper.h`. Harness dependencies: DejaGnu execution/compile mode selection.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. It is part of a local test family that shares scaffolding via `sources/gcc/gcc/testsuite/gcc.target/mips/branch-helper.h`. The integration point is target runtime behavior observed through return codes, `abort`, or `assert`.

## Risks
Runtime tests can fail because environment or ABI issues as well as compiler bugs, especially with floating point, endianness, or library availability in play. Shared local scaffolding means a change in one helper/header can invalidate a whole test family at once. Branch-range tests depend on exact code size, so unrelated instruction-size changes can flip expectations.

## Test/Build Signals
Execution mode: `dg-do run`.
