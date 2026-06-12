# Research: sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-14.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-14.c` checks the x86 `interrupt` attribute and related ABI/prologue rules for interrupt 14 under options such as "-O2 -mgeneral-regs-only -mno-cld -mno-iamcu -mpush-args -mno-accumulate-outgoing-args".

## Important APIs/Data Structures
- Defined functions: `fn1, fn2`.
- Referenced external entry points: `bar`.

## Control Flow
The dominant flow is interrupt-entry oriented rather than an ordinary library call path. The file defines one or more handlers or handler-shaped functions, forces GCC to synthesize prologue/epilogue logic, and then validates register saves, stack discipline, and return instructions with assembler scans.

## Dependencies
Direct compile options: `"-O2 -mgeneral-regs-only -mno-cld -mno-iamcu -mpush-args -mno-accumulate-outgoing-args"`.

## Integration Points
The main integration point is x86 interrupt ABI lowering, including prologue/epilogue generation, preserved-register policy, red-zone rules, and `iret`/`iretq` selection. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Behavioral checks can fail after legitimate ABI or runtime-environment changes if saved-register policy, host feature detection, or floating-point mode handling shifts. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mgeneral-regs-only -mno-cld -mno-iamcu -mpush-args -mno-accumulate-outgoing-args"`.
- `dg-final` checks: 13 parsed directives, including 0 raw scans, 7 counted scans, 6 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `movups\[\\t .\]*%(x|y|z)mm\[0-9\]+, (push|pop)(l|q)\[\\t \]*%(r|e)(a|b|c|d)x, (push|pop)l\[\\t \]*%edi, (push|pop)(l|q)\[\\t \]*%(r|e)si, (push|pop)q\[\\t \]*%r\[8-9\]+, (push|pop)q\[\\t \]*%r1\[0-5\]+, and 7 more`.
