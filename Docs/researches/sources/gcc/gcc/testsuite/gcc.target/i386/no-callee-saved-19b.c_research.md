# Research: sources/gcc/gcc/testsuite/gcc.target/i386/no-callee-saved-19b.c

## Purpose
Keep labels and directives ('.cfi_startproc', '.cfi_endproc'). In the GCC i386 testsuite, this file is a compile-focused regression for `no callee saved 19b` whose main contract is the generated backend shape rather than a full functional workload.

## Important APIs/Data Structures
- The file is intentionally small, so its practical API surface is the DejaGNU directive set plus the single function body or declaration being compiled.

## Control Flow
- DejaGNU compiles the file with its declared options but does not execute it, so the source is intentionally shaped for backend observability rather than runtime coverage.
- After compilation, `dg-final` directives scan the assembler or dumps for specific instruction forms, counts, or forbidden fallback sequences.

## Dependencies
- Direct includes: `"no-callee-saved-19a.c"`.
- Primary compiler configuration comes from: `"-O2 -mx32 -fno-pic -mtune=generic -msse2 -mno-avx -mno-mmx -mno-80387 -mno-apxf -mtune-ctrl=prologue_using_move,epilogue_using_move"`.

## Integration Points
- The file plugs into the GCC testsuite through DejaGNU directives that select the target environment, optimization level, and pass/fail mechanism for this exact x86 regression shape.
- The decisive backend integration signal is the post-build scan for patterns such as `**`, ` `, ` { target `.

## Risks
- Assembler and dump regexes are brittle, so harmless mnemonic spelling, operand formatting, or scheduling changes can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGNU mode: `compile { target { *-*-linux* && maybe_x32`.
- Key `dg-options`: `"-O2 -mx32 -fno-pic -mtune=generic -msse2 -mno-avx -mno-mmx -mno-80387 -mno-apxf -mtune-ctrl=prologue_using_move,epilogue_using_move"`.
- `dg-final` scans look for or forbid: `**`, ` `, ` { target `.
