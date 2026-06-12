# Research: sources/gcc/gcc/testsuite/gcc.target/mips/int-moves-1.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, exercising a small, purpose-built code shape centered on `foo`.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `mode(TI`. Defined functions: `foo`, `bar`. Key file-scope objects or value carriers: `g`, `gstuff`, `i1`, `i2`, `i3`, `i4`, `x`.

## Control Flow
Control is split across a small helper set: `foo`, `bar`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. Extern declarations tie the file to linker-visible symbols or sibling translation units that complete the scenario.

## Risks
The dominant risk is backend-output drift: these tests are intentionally tiny, so equivalent code-generation changes can require expectation updates.

## Test/Build Signals
Option surface: `dg-options "(-mips16) -mgp64 -EL"`.
