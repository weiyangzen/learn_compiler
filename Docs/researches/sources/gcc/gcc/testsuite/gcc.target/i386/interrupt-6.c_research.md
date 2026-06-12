# Research: sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-6.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-6.c` checks the x86 `interrupt` attribute and related ABI/prologue rules for interrupt 6 under options such as "-O2 -mgeneral-regs-only -mno-cld".

## Important APIs/Data Structures
- Defined functions: `fn1, fn2, fn3, fn4, fn5`.
- Referenced external entry points: `fn5`.
- Named data structures or aliases: `error`.
- GCC attributes that shape semantics: `interrupt`.

## Control Flow
The dominant flow is interrupt-entry oriented rather than an ordinary library call path. The file defines one or more handlers or handler-shaped functions, forces GCC to synthesize prologue/epilogue logic, and then validates register saves, stack discipline, and return instructions with assembler scans.

## Dependencies
Direct compile options: `"-O2 -mgeneral-regs-only -mno-cld"`.

## Integration Points
The main integration point is x86 interrupt ABI lowering, including prologue/epilogue generation, preserved-register policy, red-zone rules, and `iret`/`iretq` selection. Diagnostic-oriented cases also couple to frontend parsing and diagnostic formatting.

## Risks
Behavioral checks can fail after legitimate ABI or runtime-environment changes if saved-register policy, host feature detection, or floating-point mode handling shifts. Attribute-heavy cases depend on both frontend parsing and the backend honoring those attributes consistently.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mgeneral-regs-only -mno-cld"`.
- Expected errors: `"interrupt service routine should have 'unsigned \(long long |long |\)int' as the second argument", "interrupt service routine can only have a pointer argument and an optional integer argument", "interrupt service routine should have a pointer as the first argument", "interrupt service routine should have .* the .* argument", "interrupt service routine must return 'void'"`.
- `dg-final` checks: 0 parsed directives, including 0 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
