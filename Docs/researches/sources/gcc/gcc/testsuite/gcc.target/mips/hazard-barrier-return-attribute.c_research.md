# Research: sources/gcc/gcc/testsuite/gcc.target/mips/hazard-barrier-return-attribute.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, exercising a small, purpose-built code shape centered on `__attribute__`.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `use_hazard_barrier_return`. Defined functions: `__attribute__`, `foo1`. Externally provided functions/symbols consumed here: `bar`.

## Control Flow
Control is split across a small helper set: `__attribute__`, `foo1`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps. Extern declarations tie the file to linker-visible symbols or sibling translation units that complete the scenario.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "isa_rev>=2 -mno-mips16"`. Post-build checks: assembler count regexes, positive assembler regexes.
