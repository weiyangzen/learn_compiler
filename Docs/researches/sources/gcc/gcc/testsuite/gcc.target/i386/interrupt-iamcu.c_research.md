# Research: sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-iamcu.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-iamcu.c` checks the x86 `interrupt` attribute and related ABI/prologue rules for interrupt iamcu under options such as "-O2 -mgeneral-regs-only -mno-cld -miamcu -maccumulate-outgoing-args".

## Important APIs/Data Structures
- Defined functions: `foo`.
- Referenced external entry points: `foo, bar`.

## Control Flow
The dominant flow is interrupt-entry oriented rather than an ordinary library call path. The file defines one or more handlers or handler-shaped functions, forces GCC to synthesize prologue/epilogue logic, and then validates register saves, stack discipline, and return instructions with assembler scans.

## Dependencies
Direct compile options: `"-O2 -mgeneral-regs-only -mno-cld -miamcu -maccumulate-outgoing-args"`.

## Integration Points
The main integration point is x86 interrupt ABI lowering, including prologue/epilogue generation, preserved-register policy, red-zone rules, and `iret`/`iretq` selection. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Behavioral checks can fail after legitimate ABI or runtime-environment changes if saved-register policy, host feature detection, or floating-point mode handling shifts.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mgeneral-regs-only -mno-cld -miamcu -maccumulate-outgoing-args"`.
- `dg-final` checks: 15 parsed directives, including 0 raw scans, 15 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `pushl\[\\t \]*%eax, pushl\[\\t \]*%ebx, pushl\[\\t \]*%ecx, pushl\[\\t \]*%edx, pushl\[\\t \]*%edi, pushl\[\\t \]*%esi, and 9 more`.
