# Research: sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-24.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-24.c` checks the x86 `interrupt` attribute and related ABI/prologue rules for interrupt 24 under options such as "-O2 -mgeneral-regs-only -mno-cld -mno-iamcu -mno-push-args".

## Important APIs/Data Structures
- Defined functions: `foo`.
- Referenced external entry points: `bar`.

## Control Flow
The dominant flow is interrupt-entry oriented rather than an ordinary library call path. The file defines one or more handlers or handler-shaped functions, forces GCC to synthesize prologue/epilogue logic, and then validates register saves, stack discipline, and return instructions with assembler scans.

## Dependencies
Direct compile options: `"-O2 -mgeneral-regs-only -mno-cld -mno-iamcu -mno-push-args"`.

## Integration Points
The main integration point is x86 interrupt ABI lowering, including prologue/epilogue generation, preserved-register policy, red-zone rules, and `iret`/`iretq` selection. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Behavioral checks can fail after legitimate ABI or runtime-environment changes if saved-register policy, host feature detection, or floating-point mode handling shifts. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mgeneral-regs-only -mno-cld -mno-iamcu -mno-push-args"`.
- `dg-final` checks: 5 parsed directives, including 0 raw scans, 0 counted scans, 5 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `movups\[\\t \]*%(x|y|z)mm\[0-9\]+, (push|pop)(l|q)\[\\t \]*%(r|e)(a|b|c|d)x, (push|pop)(l|q)\[\\t \]*%(r|e)(d|s)i, (push|pop)(l|q)\[\\t \]*%(r|e)bp, (push|pop)q\[\\t \]*%r\[0-9\]+`.
