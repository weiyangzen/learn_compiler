# Research: sources/gcc/gcc/testsuite/gcc.target/mips/compact-branches-6.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking branch selection or branch-distance handling; checking compact-branch emission rules.

## Important APIs/Data Structures
Defined functions: `foo`.

## Control Flow
The file is effectively a single-entry test centered on `foo`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression. Branch-range tests depend on exact code size, so unrelated instruction-size changes can flip expectations.

## Test/Build Signals
Option surface: `dg-options "-mno-abicalls -fno-PIC -mcompact-branches=optimal isa_rev>=6"`. Post-build checks: positive assembler regexes.
