# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vector-compare-5.c

## Purpose
- language-level vector comparison lowering coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. Vectorizer dump patterns are part of the pass/fail criteria.

## Important APIs/Data Structures
- Functions or generated entry points under test: g, h, i, k, m, n.
- Key intrinsics/builtins referenced directly: vector_size.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: g, h, i, k, m, n.

## Dependencies
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O2"; dg-additional-options "-fdump-tree-original-all".

## Integration Points
- The test integrates with the vectorizer dump pipeline, not just the assembler printer, so both pass structure and final code matter.

## Risks
- Tree-dump expectations can become brittle when vectorizer diagnostics or loop-discovery wording changes.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O2"; dg-additional-options "-fdump-tree-original-all".
- Vectorizer dump signals: `\\s*\\*tD\\.\\d+\\s*=\\s*\\{\\s*-1(?:,\\s*-1){3}\\s*\\}\\s*;` x1; `\\s*\\*tD\\.\\d+\\s*=\\s*\\{\\s*0(?:,\\s*0){3}\\s*\\}\\s*;` x3; `\\s*\\*zD\\.\\d+\\s*=\\s*\\{\\s*-1(?:,\\s*-1){3}\\s*\\}\\s*;` x2; `.*\\*zD\\.\\d+\\s*=\\s*VEC_COND_EXPR\\s*<\\s*\\*xD\\.\\d+\\s*>=\\s*VIEW_CONVERT_EXPR<v4iD\\.\\d+>\\(\\*yD\\.\\d+\\)\\s*,\\s*\\{\\s*-1(,\\s*-1){3}\\s*\\}\\s*,\\s*\\{\\s*0(,\\s*0){3}\\s*\\}\\s*>\\s*;`; `.*\\*zD\\.\\d+\\s*=\\s*VEC_COND_EXPR\\s*<\\s*\\*xD\\.\\d+\\s*==\\s*VIEW_CONVERT_EXPR<v4iD\\.\\d+>\\(\\*yD\\.\\d+\\)\\s*,\\s*\\{\\s*-1(,\\s*-1){3}\\s*\\}\\s*,\\s*\\{\\s*0(,\\s*0){3}\\s*\\}\\s*>\\s*;`; `.*\\*tD\\.\\d+\\s*=\\s*VEC_COND_EXPR\\s*<\\s*\\*xD\\.\\d+\\s*<\\s*VIEW_CONVERT_EXPR<v4iD\\.\\d+>\\(\\*yD\\.\\d+\\)\\s*,\\s*\\{\\s*-1(,\\s*-1){3}\\s*\\}\\s*,\\s*\\{\\s*0(,\\s*0){3}\\s*\\}\\s*>\\s*;`.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
