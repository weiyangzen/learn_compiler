# Research: sources/gcc/gcc/testsuite/gcc.target/i386/memcpy-1.c

## Purpose
A and B are aligned, but we used to lose track of it. Ensure that memcpy is inlined and alignment prologue is missing. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/memcpy-1.c` is an x86 GCC testsuite memory-builtin case.

## Important APIs/Data Structures
- Defined functions: `t`.
- GCC builtins used directly: `__builtin_memcpy`.
- File-scope state or operands under test: `a, b`.

## Control Flow
The file is organized as isolated helper routines (`t`). Each routine encodes one operand shape or backend corner case, and 3 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O2 -march=pentiumpro -minline-all-stringops -fno-common"`. Named option bundles from the harness: `bind_pic_locally`. Effective-target prerequisites: `ia32`.

## Integration Points
The file integrates tree-optimization decisions, builtin expansion, vectorizer choices, and x86 string/move instruction selection for memory operation lowering. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -march=pentiumpro -minline-all-stringops -fno-common"`.
- `dg-add-options`: `bind_pic_locally`.
- `dg-require-effective-target`: `ia32`.
- `dg-final` checks: 4 parsed directives, including 3 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `rep, movs, test, \.L?:`.
