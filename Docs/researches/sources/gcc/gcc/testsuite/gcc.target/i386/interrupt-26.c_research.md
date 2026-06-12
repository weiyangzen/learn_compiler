# Research: sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-26.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-26.c` checks the x86 `interrupt` attribute and related ABI/prologue rules for interrupt 26 under options such as "-Os -mgeneral-regs-only -mno-cld".

## Important APIs/Data Structures
- Defined functions: `foo`.
- GCC builtins used directly: `__builtin_memset`.

## Control Flow
The dominant flow is interrupt-entry oriented rather than an ordinary library call path. The file defines one or more handlers or handler-shaped functions, forces GCC to synthesize prologue/epilogue logic, and then validates register saves, stack discipline, and return instructions with assembler scans.

## Dependencies
Direct compile options: `"-Os -mgeneral-regs-only -mno-cld"`.

## Integration Points
The main integration point is x86 interrupt ABI lowering, including prologue/epilogue generation, preserved-register policy, red-zone rules, and `iret`/`iretq` selection. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Behavioral checks can fail after legitimate ABI or runtime-environment changes if saved-register policy, host feature detection, or floating-point mode handling shifts.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-Os -mgeneral-regs-only -mno-cld"`.
- `dg-final` checks: 2 parsed directives, including 1 raw scans, 1 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `stosb, \tcld`.
