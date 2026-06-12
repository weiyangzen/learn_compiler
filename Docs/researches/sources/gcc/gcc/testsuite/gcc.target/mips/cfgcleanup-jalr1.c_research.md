# Research: sources/gcc/gcc/testsuite/gcc.target/mips/cfgcleanup-jalr1.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, exercising a small, purpose-built code shape centered on `test`.

## Important APIs/Data Structures
Defined functions: `test`. Externally provided functions/symbols consumed here: `foo`, `bar`.

## Control Flow
Conditional branches are present, often to force a target-specific compare/branch or bit-test sequence. The file is effectively a single-entry test centered on `test`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps. Extern declarations tie the file to linker-visible symbols or sibling translation units that complete the scenario.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "-mabicalls -fpic -mno-mips16 -mno-micromips"`. Post-build checks: negative assembler regexes, positive assembler regexes.
