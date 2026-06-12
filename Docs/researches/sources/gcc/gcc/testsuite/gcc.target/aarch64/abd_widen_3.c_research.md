# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/abd_widen_3.c

## Purpose
This file checks recognition of an absolute-difference idiom on AArch64. It uses simple loops over arrays so the vectorizer/combine passes can form `sabd`, `uabd`, widening, or fallback sequences depending on the case.

## Important APIs/Data Structures
Preprocessor hooks/macros used here include N, ABD_ABS. The important API shape is the array kernel signature with `restrict` pointers and the absolute-difference idiom that vector passes attempt to recognize.

## Control Flow
The important flow is the counted `for` loop over vectorizable arrays. By keeping the loop body to a difference plus absolute-value idiom, the test leaves the compiler a clear opportunity either to form ABD instructions or to fall back when the pattern should not match.

## Dependencies
Local dependencies from the listed set are sources/gcc/gcc/testsuite/gcc.target/aarch64/abd.h. Compiler-provided or system headers referenced directly are abd.h.

## Integration Points
These tests integrate with the standard GCC target testsuite flow: compile or run under AArch64-specific options, then inspect either program behavior or emitted assembly. Observed harness directives include dg-do compile , dg-options "-Ofast" .

## Risks
Assembly regexes and body matchers are intentionally strict, so benign scheduling or mnemonic-selection changes can break the test even when semantics remain correct.

## Test/Build Signals
Primary harness action: dg-do compile . Notable build options: dg-options "-Ofast" . Assembler shape is part of the acceptance signal, so this test is exercising backend emission details rather than just successful compilation.
