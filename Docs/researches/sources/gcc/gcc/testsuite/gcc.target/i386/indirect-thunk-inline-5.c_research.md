# Research: sources/gcc/gcc/testsuite/gcc.target/i386/indirect-thunk-inline-5.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/indirect-thunk-inline-5.c` is a retpoline/indirect-branch lowering regression for indirect thunk inline 5. Its main contract is the exact shape of thunked jumps or calls in emitted assembly.

## Important APIs/Data Structures
- Defined functions: `foo`.
- Referenced external entry points: `bar`.

## Control Flow
The file is organized as isolated helper routines (`foo`). Each routine encodes one operand shape or backend corner case, and 5 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O2 -mno-indirect-branch-register -mfunction-return=keep -fpic -fno-plt -mindirect-branch=thunk-inline"`.

## Integration Points
The main integration point is the x86 indirect-branch mitigation machinery: thunk insertion, return-policy options, PIC mode, and final assembly spelling of retpoline sequences. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mno-indirect-branch-register -mfunction-return=keep -fpic -fno-plt -mindirect-branch=thunk-inline"`.
- `dg-final` checks: 6 parsed directives, including 5 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `mov(?:l|q)\[ \t\]*bar@GOT, jmp\[ \t\]*\.LIND, call\[ \t\]*\.LIND, __x86_indirect_thunk`.
