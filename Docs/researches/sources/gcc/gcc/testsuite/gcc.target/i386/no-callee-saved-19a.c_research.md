# Research: sources/gcc/gcc/testsuite/gcc.target/i386/no-callee-saved-19a.c

## Purpose
Keep labels and directives ('.cfi_startproc', '.cfi_endproc'). In the GCC i386 testsuite, this file is a compile-focused regression for `no callee saved 19a` whose main contract is the generated backend shape rather than a full functional workload.

## Important APIs/Data Structures
- Defined functions and test entrypoints: `end`, `inc`, `dec`, `start`.
- Externally provided or forward-declared call sites: `void`.
- Named types or data containers: `accumulator`.
- Code-generation-sensitive attributes in play: `no_callee_saved_registers`, `no_caller_saved_registers`.

## Control Flow
- DejaGNU compiles the file with its declared options but does not execute it, so the source is intentionally shaped for backend observability rather than runtime coverage.
- The main control surface is `end`, `inc`, `dec`, `start`, which encode the operation or attribute combination GCC must lower.
- After compilation, `dg-final` directives scan the assembler or dumps for specific instruction forms, counts, or forbidden fallback sequences.

## Dependencies
- Primary compiler configuration comes from: `"-O2 -fno-pic -mtune=generic -msse2 -mno-avx -mno-mmx -mno-80387 -mno-apxf -mtune-ctrl=prologue_using_move,epilogue_using_move"`.

## Integration Points
- The file plugs into the GCC testsuite through DejaGNU directives that select the target environment, optimization level, and pass/fail mechanism for this exact x86 regression shape.
- Several integration points are x86 function attributes themselves, notably `no_callee_saved_registers`, `no_caller_saved_registers`; these force interaction with backend-specific calling convention, multiversioning, or prologue logic.
- The decisive backend integration signal is the post-build scan for patterns such as `**`, ` `, ` { target `.

## Risks
- Assembler and dump regexes are brittle, so harmless mnemonic spelling, operand formatting, or scheduling changes can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGNU mode: `compile { target { *-*-linux* && lp64`.
- Key `dg-options`: `"-O2 -fno-pic -mtune=generic -msse2 -mno-avx -mno-mmx -mno-80387 -mno-apxf -mtune-ctrl=prologue_using_move,epilogue_using_move"`.
- `dg-final` scans look for or forbid: `**`, ` `, ` { target `.
