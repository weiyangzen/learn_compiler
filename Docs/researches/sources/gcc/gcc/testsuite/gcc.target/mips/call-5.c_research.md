# Research: sources/gcc/gcc/testsuite/gcc.target/mips/call-5.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking call expansion, PIC call relocations, or tail-call lowering.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `noinline`; `visibility ("hidden"`. Defined functions: `__attribute__`, `f`, `h`, `g`, `j`, `k`. Key file-scope objects or value carriers: `return`.

## Control Flow
Inline assembly is used either as the thing being tested or as a size/alignment anchor that forces exact backend decisions. The file defines a family of closely related helpers so the same backend feature is exercised across many signature or operand variants.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "-mno-micromips -mrelax-pic-calls -mshared -foptimize-sibling-calls -mabi=n32"`. Post-build checks: positive assembler regexes.
