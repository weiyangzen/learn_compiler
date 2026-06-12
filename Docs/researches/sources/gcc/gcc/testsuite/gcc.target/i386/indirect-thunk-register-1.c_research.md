# Research: sources/gcc/gcc/testsuite/gcc.target/i386/indirect-thunk-register-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/indirect-thunk-register-1.c` is a retpoline/indirect-branch lowering regression for indirect thunk register 1. Its main contract is the exact shape of thunked jumps or calls in emitted assembly.

## Important APIs/Data Structures
- Defined functions: `male_indirect_jump`.
- Named data structures or aliases: `dispatch`.
- File-scope state or operands under test: `dispatch`.

## Control Flow
The file is organized as isolated helper routines (`male_indirect_jump`). Each routine encodes one operand shape or backend corner case, and 5 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O2 -mindirect-branch=thunk -mindirect-branch-register "`. Additional compile options: `"-fno-pic"`.

## Integration Points
The main integration point is the x86 indirect-branch mitigation machinery: thunk insertion, return-policy options, PIC mode, and final assembly spelling of retpoline sequences. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mindirect-branch=thunk -mindirect-branch-register "`.
- `dg-additional-options`: `"-fno-pic"`.
- `dg-final` checks: 8 parsed directives, including 5 raw scans, 0 counted scans, 3 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `jmp\[ \t\]*_?__x86_indirect_thunk_(r|e)ax, mov\[ \t\](%eax|%rax), \\((%esp|%rsp)\\), push(?:l|q)\[ \t\]*_?dispatch, pushq\[ \t\]%rax, _?__x86_indirect_thunk\n`.
