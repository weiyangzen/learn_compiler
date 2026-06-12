# Research: sources/gcc/gcc/testsuite/gcc.target/i386/memcpy-strategy-5.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/memcpy-strategy-5.c` is a memory-operation regression for memcpy strategy 5. It constrains how GCC expands, inlines, or vectorizes `memcpy`/`memset` patterns on i386 targets.

## Important APIs/Data Structures
- Defined functions: `foo`.
- GCC builtins used directly: `__builtin_memcpy`.

## Control Flow
The file is organized as isolated helper routines (`foo`). Each routine encodes one operand shape or backend corner case, and 2 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O2 -march=tigerlake -mno-sse"`.

## Integration Points
The file integrates tree-optimization decisions, builtin expansion, vectorizer choices, and x86 string/move instruction selection for memory operation lowering. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -march=tigerlake -mno-sse"`.
- `dg-final` checks: 3 parsed directives, including 2 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `jmp\t_?memcpy, call\t_?memcpy, rep movsb`.
