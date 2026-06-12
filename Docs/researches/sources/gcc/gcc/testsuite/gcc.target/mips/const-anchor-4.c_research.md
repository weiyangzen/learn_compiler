# Research: sources/gcc/gcc/testsuite/gcc.target/mips/const-anchor-4.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, exercising a small, purpose-built code shape centered on `f`.

## Important APIs/Data Structures
Defined functions: `f`. Externally provided functions/symbols consumed here: `g`.

## Control Flow
The file is effectively a single-entry test centered on `f`.

## Dependencies
Harness dependencies: assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps. Extern declarations tie the file to linker-visible symbols or sibling translation units that complete the scenario.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Post-build checks: negative assembler regexes, positive assembler regexes.
