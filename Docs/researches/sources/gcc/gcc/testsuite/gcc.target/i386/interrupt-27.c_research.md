# Research: sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-27.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-27.c` checks the x86 `interrupt` attribute and related ABI/prologue rules for interrupt 27 under options such as "-O2 -mgeneral-regs-only -mcld".

## Important APIs/Data Structures
- Defined functions: `foo`.
- Referenced external entry points: `bar`.

## Control Flow
The dominant flow is interrupt-entry oriented rather than an ordinary library call path. The file defines one or more handlers or handler-shaped functions, forces GCC to synthesize prologue/epilogue logic, and then validates register saves, stack discipline, and return instructions with assembler scans.

## Dependencies
Direct compile options: `"-O2 -mgeneral-regs-only -mcld"`.

## Integration Points
The main integration point is x86 interrupt ABI lowering, including prologue/epilogue generation, preserved-register policy, red-zone rules, and `iret`/`iretq` selection. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Behavioral checks can fail after legitimate ABI or runtime-environment changes if saved-register policy, host feature detection, or floating-point mode handling shifts. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mgeneral-regs-only -mcld"`.
- `dg-final` checks: 3 parsed directives, including 0 raw scans, 2 counted scans, 1 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `iret, iretq, \tcld`.
