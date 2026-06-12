# Research: sources/gcc/gcc/testsuite/gcc.target/i386/no-callee-saved-10.c

## Purpose
This file is a compile-only GCC i386 testcase for `no callee saved 10`. It is written to make GCC choose a particular x86 lowering, optimization, or attribute handling path and then validates that result through the testsuite harness.

## Important APIs/Data Structures
- Defined functions and test entrypoints: `foo`.
- Externally provided or forward-declared call sites: `bar`.
- Code-generation-sensitive attributes in play: `no_callee_saved_registers`, `no_caller_saved_registers`.

## Control Flow
- DejaGNU compiles the file with its declared options but does not execute it, so the source is intentionally shaped for backend observability rather than runtime coverage.
- The main control surface is `foo`, which encode the operation or attribute combination GCC must lower.
- After compilation, `dg-final` directives scan the assembler or dumps for specific instruction forms, counts, or forbidden fallback sequences.

## Dependencies
- Primary compiler configuration comes from: `"-O2 -mgeneral-regs-only -mtune-ctrl=^prologue_using_move,^epilogue_using_move"`.

## Integration Points
- The file plugs into the GCC testsuite through DejaGNU directives that select the target environment, optimization level, and pass/fail mechanism for this exact x86 regression shape.
- Several integration points are x86 function attributes themselves, notably `no_callee_saved_registers`, `no_caller_saved_registers`; these force interaction with backend-specific calling convention, multiversioning, or prologue logic.
- The decisive backend integration signal is the post-build scan for patterns such as `jmp\[\\t \]+_?bar`, `call\[\\t \]+_?bar`, `push(?:l|q)\[\\t \]*%(?:e|r)ax`, `push(?:l|q)\[\\t \]*%(?:e|r)bx`, `push(?:l|q)\[\\t \]*%(?:e|r)cx`, `push(?:l|q)\[\\t \]*%(?:e|r)dx`, `push(?:l|q)\[\\t \]*%(?:e|r)bp`, `push(?:l|q)\[\\t \]*%(?:e|r)si`, and 24 more.

## Risks
- Assembler and dump regexes are brittle, so harmless mnemonic spelling, operand formatting, or scheduling changes can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGNU mode: `compile { target *-*-linux*`.
- Key `dg-options`: `"-O2 -mgeneral-regs-only -mtune-ctrl=^prologue_using_move,^epilogue_using_move"`.
- `dg-final` scans look for or forbid: `jmp\[\\t \]+_?bar`, `call\[\\t \]+_?bar`, `push(?:l|q)\[\\t \]*%(?:e|r)ax`, `push(?:l|q)\[\\t \]*%(?:e|r)bx`, `push(?:l|q)\[\\t \]*%(?:e|r)cx`, `push(?:l|q)\[\\t \]*%(?:e|r)dx`, `push(?:l|q)\[\\t \]*%(?:e|r)bp`, `push(?:l|q)\[\\t \]*%(?:e|r)si`, `push(?:l|q)\[\\t \]*%(?:e|r)di`, `pushq\[\\t \]*%r8`, and 22 more.
