# Research: sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-3.c` checks the x86 `interrupt` attribute and related ABI/prologue rules for interrupt 3 under options such as "-O2 -mgeneral-regs-only -mno-cld -g".

## Important APIs/Data Structures
- Defined functions: `fn`.
- GCC attributes that shape semantics: `interrupt`.

## Control Flow
The dominant flow is interrupt-entry oriented rather than an ordinary library call path. The file defines one or more handlers or handler-shaped functions, forces GCC to synthesize prologue/epilogue logic, and then validates register saves, stack discipline, and return instructions with assembler scans.

## Dependencies
Direct compile options: `"-O2 -mgeneral-regs-only -mno-cld -g"`.

## Integration Points
The main integration point is x86 interrupt ABI lowering, including prologue/epilogue generation, preserved-register policy, red-zone rules, and `iret`/`iretq` selection. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Behavioral checks can fail after legitimate ABI or runtime-environment changes if saved-register policy, host feature detection, or floating-point mode handling shifts. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings. Attribute-heavy cases depend on both frontend parsing and the backend honoring those attributes consistently.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mgeneral-regs-only -mno-cld -g"`.
- `dg-final` checks: 5 parsed directives, including 2 raw scans, 2 counted scans, 1 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `(add|lea)(?:l|q)\[\\t \]*\\\$?8.*,\[\\t \]*%\[re\]?sp, (addl|leal).*4.*%esp, iret, iretq, \tcld`.
