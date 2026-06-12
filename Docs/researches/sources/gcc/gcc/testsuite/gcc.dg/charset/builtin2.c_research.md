# Research: sources/gcc/gcc/testsuite/gcc.dg/charset/builtin2.c

## Purpose
Exercises execution-character-set handling for builtin2.c, focusing on whether inline assembly, attributes, literals, builtins, or magic identifiers are translated or left untouched where required.

## Important APIs/Data Structures
Defined functions: `foo`. The central interfaces are literal-bearing forms that GCC may or may not translate: `asm` strings, `__FUNCTION__`, section attributes, string literals, and builtin-foldable library calls.

## Control Flow
Each file drives one narrow frontend path: parse an asm statement, attach an attribute, materialize a literal, fold a builtin, or assign `__FUNCTION__`. DejaGnu then inspects assembly or runtime behavior to decide whether translation happened in the right places.

## Dependencies
Headers: `<stdio.h>`. Primary DejaGnu controls: `dg-do compile, dg-require-iconv "IBM1047", dg-options "-O2 -fexec-charset=IBM1047", dg-final { scan-assembler-not "printf", dg-final { scan-assembler-not "fprintf", dg-final { scan-assembler-not "sprintf"`. Most files depend on `dg-require-iconv "IBM1047"`, so the suite only runs where GCC can translate execution-charset literals through that encoding.

## Integration Points
Touches multiple translation points where GCC handles string-like tokens: assembler templates, section names, builtins, identifiers such as `__FUNCTION__`, and raw string literals. DejaGnu integrates by checking emitted assembler text or runtime behavior.

## Risks
The main risk is translating the wrong string domain: asm templates and section names often must stay byte-stable, while ordinary execution-character-set literals must translate. The tests are also encoding-environment sensitive.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-O2 -fexec-charset=IBM1047"`. Relies on post-build dump or assembler scans.
