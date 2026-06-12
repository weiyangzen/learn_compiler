# Research: sources/gcc/gcc/testsuite/gcc.dg/array-quals-1.c

## Purpose
Test for various combinations of const, arrays and typedefs: should never actually get const on the final array type, but all should end up in a read-only section. PR c/12165. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The test is mostly declaration-driven and relies on compile-time constraints rather than a runtime path.

## Important APIs/Data Structures
Type aliases: typedef const int ci; typedef int ia[2]; typedef const int cia[2]. File-scope objects or static assertions: static const int a[2] = { 1, 2 }; const int a1[2] = { 1, 2 }; static ci b[2] = { 3, 4 }; ci b1[2] = { 3, 4 }; static const ia c = { 5, 6 }; const ia c1 = { 5, 6 }; ....

## Control Flow
The file has little executable flow and instead relies on declaration layout or static constraints to trigger the intended compiler behavior.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: compile. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Control-flow reshaping around `switch` statements can alter scope/lifetime semantics and invalidate the intended coverage. Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-Wno-discarded-array-qualifiers" } */ | /* { dg-additional-options "-fno-pie" { target pie } } */ | /* { dg-final { scan-assembler-not "\\.data(?!\\.rel\\.ro)" { xfail powerpc*-*-aix* mmix-*-* x86_64-*-mingw* } } } */ | /* { dg-final { scan-assembler-symbol-section {^_?a$} {^\.(const|rodata|srodata|sdata)|\[RO\]} } } */ | /* { dg-final { scan-assembler-symbol-section {^_?a1$} {^\.(const|rodata|srodata|sdata)|\[RO\]} } } */ | /* { dg-final { scan-assembler-symbol-section {^_?b$} {^\.(const|rodata|srodata|sdata)|\[RO\]} } } */ | /* { dg-final { scan-assembler-symbol-section {^_?b1$} {^\.(const|rodata|srodata|sdata)|\[RO\]} } } */ | .... Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=21, target-requirements=0, option-blocks=2, skip-rules=0.
