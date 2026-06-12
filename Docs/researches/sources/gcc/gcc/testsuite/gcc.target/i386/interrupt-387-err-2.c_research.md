# Research: sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-387-err-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-387-err-2.c` checks the x86 `interrupt` attribute and related ABI/prologue rules for interrupt 387 err 2 under options such as "-O2 -mgeneral-regs-only -mno-cld -m80387 -mlong-double-80 -mno-iamcu".

## Important APIs/Data Structures
- Defined functions: `fn1`.
- GCC attributes that shape semantics: `no_caller_saved_registers`.

## Control Flow
The dominant flow is interrupt-entry oriented rather than an ordinary library call path. The file defines one or more handlers or handler-shaped functions, forces GCC to synthesize prologue/epilogue logic, and then validates register saves, stack discipline, and return instructions with assembler scans.

## Dependencies
Direct compile options: `"-O2 -mgeneral-regs-only -mno-cld -m80387 -mlong-double-80 -mno-iamcu"`.

## Integration Points
The main integration point is x86 interrupt ABI lowering, including prologue/epilogue generation, preserved-register policy, red-zone rules, and `iret`/`iretq` selection.

## Risks
Behavioral checks can fail after legitimate ABI or runtime-environment changes if saved-register policy, host feature detection, or floating-point mode handling shifts. Attribute-heavy cases depend on both frontend parsing and the backend honoring those attributes consistently.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mgeneral-regs-only -mno-cld -m80387 -mlong-double-80 -mno-iamcu"`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
