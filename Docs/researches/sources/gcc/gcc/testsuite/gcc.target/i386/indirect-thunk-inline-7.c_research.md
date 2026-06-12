# Research: sources/gcc/gcc/testsuite/gcc.target/i386/indirect-thunk-inline-7.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/indirect-thunk-inline-7.c` is a retpoline/indirect-branch lowering regression for indirect thunk inline 7. Its main contract is the exact shape of thunked jumps or calls in emitted assembly.

## Important APIs/Data Structures
- Defined functions: `bar`.

## Control Flow
The file is organized as isolated helper routines (`bar`). Each routine encodes one operand shape or backend corner case, and 5 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O2 -mno-indirect-branch-register -mfunction-return=keep -mindirect-branch=thunk-inline -fjump-tables"`. Additional compile options: `"-fno-pic"`.

## Integration Points
The main integration point is the x86 indirect-branch mitigation machinery: thunk insertion, return-policy options, PIC mode, and final assembly spelling of retpoline sequences. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mno-indirect-branch-register -mfunction-return=keep -mindirect-branch=thunk-inline -fjump-tables"`.
- `dg-additional-options`: `"-fno-pic"`.
- `dg-final` checks: 7 parsed directives, including 5 raw scans, 0 counted scans, 2 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `mov(?:l|q)\[ \t\]*\.L\[0-9\]+\\(,%, pushq\[ \t\]%(r|e)ax, _?__x86_indirect_thunk`.
