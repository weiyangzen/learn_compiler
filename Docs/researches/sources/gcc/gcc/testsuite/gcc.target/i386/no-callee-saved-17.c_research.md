# Research: sources/gcc/gcc/testsuite/gcc.target/i386/no-callee-saved-17.c

## Purpose
This file is a compile-only GCC i386 testcase for `no callee saved 17`. It is written to make GCC choose a particular x86 lowering, optimization, or attribute handling path and then validates that result through the testsuite harness.

## Important APIs/Data Structures
- Defined functions and test entrypoints: `bar`.
- Externally provided or forward-declared call sites: `foo`.
- Code-generation-sensitive attributes in play: `no_caller_saved_registers`, `no_callee_saved_registers`.

## Control Flow
- DejaGNU compiles the file with its declared options but does not execute it, so the source is intentionally shaped for backend observability rather than runtime coverage.
- The main control surface is `bar`, which encode the operation or attribute combination GCC must lower.
- After compilation, `dg-final` directives scan the assembler or dumps for specific instruction forms, counts, or forbidden fallback sequences.

## Dependencies
- Primary compiler configuration comes from: `"-O2 -mtune-ctrl=^prologue_using_move,^epilogue_using_move"`.
- Conditional target-specific options are layered in with: `"-fno-PIE" { target ia32`.

## Integration Points
- The file plugs into the GCC testsuite through DejaGNU directives that select the target environment, optimization level, and pass/fail mechanism for this exact x86 regression shape.
- Several integration points are x86 function attributes themselves, notably `no_caller_saved_registers`, `no_callee_saved_registers`; these force interaction with backend-specific calling convention, multiversioning, or prologue logic.
- The decisive backend integration signal is the post-build scan for patterns such as `push`, `pop`, `call\[\\t \]+_?foo`, `jmp\[\\t \]+_?foo`.

## Risks
- Assembler and dump regexes are brittle, so harmless mnemonic spelling, operand formatting, or scheduling changes can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGNU mode: `compile`.
- Key `dg-options`: `"-O2 -mtune-ctrl=^prologue_using_move,^epilogue_using_move"`.
- Key `dg-additional-options`: `"-fno-PIE" { target ia32`.
- `dg-final` scans look for or forbid: `push`, `pop`, `call\[\\t \]+_?foo`, `jmp\[\\t \]+_?foo`.
