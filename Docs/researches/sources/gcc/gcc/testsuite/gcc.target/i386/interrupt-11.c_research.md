# Research: sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-11.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/interrupt-11.c` checks the x86 `interrupt` attribute and related ABI/prologue rules for interrupt 11 under options such as "-O2 -mgeneral-regs-only -mno-cld -mno-iamcu -mno-sse4 -mno-popcnt -maccumulate-outgoing-args".

## Important APIs/Data Structures
- Defined functions: `foo`.
- GCC builtins used directly: `__builtin_popcount`.

## Control Flow
The dominant flow is interrupt-entry oriented rather than an ordinary library call path. The file defines one or more handlers or handler-shaped functions, forces GCC to synthesize prologue/epilogue logic, and then validates register saves, stack discipline, and return instructions with assembler scans.

## Dependencies
Direct compile options: `"-O2 -mgeneral-regs-only -mno-cld -mno-iamcu -mno-sse4 -mno-popcnt -maccumulate-outgoing-args"`.

## Integration Points
The main integration point is x86 interrupt ABI lowering, including prologue/epilogue generation, preserved-register policy, red-zone rules, and `iret`/`iretq` selection. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Behavioral checks can fail after legitimate ABI or runtime-environment changes if saved-register policy, host feature detection, or floating-point mode handling shifts. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mgeneral-regs-only -mno-cld -mno-iamcu -mno-sse4 -mno-popcnt -maccumulate-outgoing-args"`.
- `dg-final` checks: 29 parsed directives, including 0 raw scans, 21 counted scans, 8 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `movups\[\\t .\]*%(x|y|z)mm\[0-9\]+, kmov.\[\\t \]*%k\[0-7\]+,\[\\t \]*\[\\-]?\[0-9\]*\\(%\[re\]?sp\\), kmov.\[\\t \]*\[0-9\]*\\(%\[re\]?sp\\),\[\\t \]*%k\[0-7\]+, pushq\[\\t \]*%rbx, pushq\[\\t \]*%r1\[2-5\]+, pushl\[\\t \]*%ebx, and 23 more`.
