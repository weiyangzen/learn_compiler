# Research: sources/gcc/gcc/testsuite/gcc.target/i386/memset-pr70308-1b.c

## Purpose
Keep labels and directives ('.cfi_startproc', '.cfi_endproc'). In context, `sources/gcc/gcc/testsuite/gcc.target/i386/memset-pr70308-1b.c` is an x86 GCC testsuite memory-builtin case.

## Important APIs/Data Structures
- Defined functions: `foo`.
- Referenced external entry points: `scanf, memset`.
- File-scope state or operands under test: `buf`.

## Control Flow
The file is organized as isolated helper routines (`foo`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O2 -march=x86-64 -fomit-frame-pointer -DUSE_SCANF -fno-stack-protector"`. Named option bundles from the harness: `check_function_bodies`. Skip conditions: `"64b Darwin does not support non-PIC" *-*-darwin*`.

## Integration Points
The file integrates tree-optimization decisions, builtin expansion, vectorizer choices, and x86 string/move instruction selection for memory operation lowering. Function-body regex checks make it sensitive to normalized assembler structure, not only raw opcode presence.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -march=x86-64 -fomit-frame-pointer -DUSE_SCANF -fno-stack-protector"`.
- `dg-add-options`: `check_function_bodies`.
- `dg-skip-if`: `"64b Darwin does not support non-PIC" *-*-darwin*`.
- `dg-final` checks: 2 parsed directives, including 0 raw scans, 0 counted scans, 1 negative scans, and 1 function-body regex checks.
- Representative matcher tokens: `**, rep stos`.
