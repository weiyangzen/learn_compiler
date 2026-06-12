# Research: sources/gcc/gcc/testsuite/gcc.target/i386/inline_attr_arch.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/inline_attr_arch.c` is a compile-focused x86 backend regression for inline attr arch. It uses DejaGnu directives and assembly expectations under options such as "-O3 -march=x86-64".

## Important APIs/Data Structures
- Defined functions: `callee, caller`.
- GCC attributes that shape semantics: `always_inline,target("arch=haswell", target("arch=icelake-server"`.

## Control Flow
The file is organized as isolated helper routines (`callee, caller`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O3 -march=x86-64"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings. Attribute-heavy cases depend on both frontend parsing and the backend honoring those attributes consistently.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O3 -march=x86-64"`.
- `dg-final` checks: 1 parsed directives, including 0 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `call\[ \t\]+callee`.
