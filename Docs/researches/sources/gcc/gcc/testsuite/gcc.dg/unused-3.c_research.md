# Research: sources/gcc/gcc/testsuite/gcc.dg/unused-3.c

## Purpose
This file contributes `gcc.dg` coverage for unused declaration and parameter diagnostics. It is a unused entity diagnostic regression testcase where `unused-3.c` preserves a compact reproducer for one GCC front-end, warning, code-generation, or vectorization contract. DejaGnu drives it as compile. The inline option contract enables -Wunused.

## Important APIs/data structures
- Callable surface: main.
- Attribute spellings: unused.
- The important interface is the declaration site being diagnosed, typically a parameter, local, or variable whose only purpose is to trigger or suppress a specific unused warning.

## Control flow
Execution-relevant entrypoints in the file are main. Statement-level control flow is intentionally shallow.

## Dependencies
Attribute syntax dependencies: unused. Compiler flag dependencies: -Wunused. The file depends primarily on the DejaGnu `gcc.dg` harness and the specific GCC pass, warning engine, or target backend behavior named by its directives and source pattern.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). `dg-warning` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/unused-3.c` integrates as a standard `gcc.dg` testcase whose outcome is determined by compile/assemble/run success, expected diagnostics, and any `dg-final` dump or assembler scans.

## Risks
The testcase is sensitive to exact diagnostic presence or wording, so front-end message churn can break it without changing the underlying semantic rule. The main risk is regression-test brittleness: small optimizer, parser, or dump-format changes can alter the observable signature this testcase checks.

## Test/build signals
Build/test signal summary: 15 source lines, 380 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-warning` marker(s), 1 function-like entrypoint(s), attribute coverage, directive-driven `gcc.dg` regression coverage.
