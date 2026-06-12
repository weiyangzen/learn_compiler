# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/cmdlne-C2.c

## Purpose
This file is a GCC `gcc.dg` testcase for traditional-cpp compatibility, old preprocessor directives, and legacy macro expansion behavior. The primary harness mode is `preprocess`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Copyright (C) 2002, 2003 Free Software Foundation, Inc.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: preprocess, dg-options: -C -traditional-cpp, dg-final: { scan-file cmdlne-C2.i "dg-final.

## Important APIs/Data Structures
- The file intentionally minimizes API surface; the relevant structure is the single malformed construct, directive, or header context being presented to GCC.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. The source is effectively straight-line, which matches a reduced compiler reproducer more than an application routine. The significant flow is token-by-token preprocessing: macro expansion order, spelling preservation, and directive evaluation are the real execution path.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: preprocess, dg-options: -C -traditional-cpp, dg-final: { scan-file cmdlne-C2.i "dg-final.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `preprocess` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/cmdlne-C2.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Preprocessor regressions are often whitespace-, spelling-, or header-search-sensitive, so tiny lexer changes can invalidate the expected token stream.

## Test/Build Signals
Build/test signal summary: 11 source lines, 273 bytes, 3 directive categories, harness mode `preprocess`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
