# Research: sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-25.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-25.c` checks the x86 `interrupt` attribute and related ABI/prologue rules for interrupt 25 under options such as "-O2 -mgeneral-regs-only -mno-cld -mno-push-args -maccumulate-outgoing-args".

## Important APIs/Data Structures
- Defined functions: `foo`.
- Referenced external entry points: `bar`.
- GCC attributes that shape semantics: `no_caller_saved_registers`.

## Control Flow
The dominant flow is interrupt-entry oriented rather than an ordinary library call path. The file defines one or more handlers or handler-shaped functions, forces GCC to synthesize prologue/epilogue logic, and then validates register saves, stack discipline, and return instructions with assembler scans.

## Dependencies
Direct compile options: `"-O2 -mgeneral-regs-only -mno-cld -mno-push-args -maccumulate-outgoing-args"`.

## Integration Points
The main integration point is x86 interrupt ABI lowering, including prologue/epilogue generation, preserved-register policy, red-zone rules, and `iret`/`iretq` selection. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Behavioral checks can fail after legitimate ABI or runtime-environment changes if saved-register policy, host feature detection, or floating-point mode handling shifts. Attribute-heavy cases depend on both frontend parsing and the backend honoring those attributes consistently.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mgeneral-regs-only -mno-cld -mno-push-args -maccumulate-outgoing-args"`.
- `dg-final` checks: 30 parsed directives, including 0 raw scans, 30 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `push(?:l|q)\[\\t \]*%(?:e|r)ax, push(?:l|q)\[\\t \]*%(?:e|r)bx, push(?:l|q)\[\\t \]*%(?:e|r)cx, push(?:l|q)\[\\t \]*%(?:e|r)dx, push(?:l|q)\[\\t \]*%(?:e|r)si, pushl\[\\t \]*%edi, and 24 more`.
