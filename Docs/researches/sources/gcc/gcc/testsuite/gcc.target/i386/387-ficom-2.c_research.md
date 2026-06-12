# Research: sources/gcc/gcc/testsuite/gcc.target/i386/387-ficom-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/387-ficom-2.c` is a small harness around `387-ficom-1.c`. Its job is to compile or run the shared implementation under i386-specific options such as "-Os -march=i386 -ffast-math -masm=att", keeping the semantic check separate from the code-generation template.

## Important APIs/Data Structures
- Local test companions included directly: `"387-ficom-1.c"`.

## Control Flow
The file's own flow is intentionally thin: it includes `387-ficom-1.c` and either forwards control into the companion's `main`/helpers or contributes just enough harness code to execute the shared logic. The real sequence of operations therefore lives in the included sibling, while this wrapper controls the mode (`run` vs `compile`).

## Dependencies
Included headers or sibling sources: `"387-ficom-1.c"`. Direct `dg-options`: `"-Os -march=i386 -ffast-math -masm=att"`. Effective-target prerequisites: `ia32`. Skip filters: `"" { *-*-* } { "-march=*" } { "-march=i386" }`.

## Integration Points
The main integration point is the i386/x86 backend, especially x87, 3DNow!, inline asm constraints, and old regression behavior. The wrapper also integrates with a sibling `.c` file that holds the shared implementation under test. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Wrapper files can hide drift if the included companion changes semantics while this harness remains trivially green.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-Os -march=i386 -ffast-math -masm=att"`.
- `dg-require-effective-target`: `ia32`.
- `dg-skip-if`: `"" { *-*-* } { "-march=*" } { "-march=i386" }`.
- `dg-final` and scan summary: 3 parsed final directive(s), 0 raw assembler scan(s), 3 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
