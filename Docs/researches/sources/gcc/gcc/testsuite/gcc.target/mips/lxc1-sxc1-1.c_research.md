# Research: sources/gcc/gcc/testsuite/gcc.target/mips/lxc1-sxc1-1.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, exercising a small, purpose-built code shape centered on `__attribute__`.

## Important APIs/Data Structures
Macros: `d_mat_entry`, `SIZE`. Target-facing attributes or type annotations: `noinline`. Defined functions: `__attribute__`, `main`. Key file-scope objects or value carriers: `rows`, `d_mat_struct`, `d_mat_t`, `kappa`, `tmp`, `SIZE`, `zeros`, `ctt`, `i`, `return`.

## Control Flow
A `for` loop appears, making loop-branch emission part of the test surface. A `while` loop appears, which adds explicit loop-control lowering to the exercised code. Conditional branches are present, often to force a target-specific compare/branch or bit-test sequence. Control is split across a small helper set: `__attribute__`, `main`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "(HAS_LXC1) -mhard-float -mno-lxc1-sxc1"`. Post-build checks: negative assembler regexes, positive assembler regexes.
