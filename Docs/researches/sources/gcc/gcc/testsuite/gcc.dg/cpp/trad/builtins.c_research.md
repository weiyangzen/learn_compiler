# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/builtins.c

## Purpose
This file is a GCC `gcc.dg` testcase for traditional-cpp compatibility, old preprocessor directives, and legacy macro expansion behavior. The primary harness mode is `run`, so success is defined by runtime completion and self-checking assertions. The leading comment states the motivating bug or scenario as `Test that builtin-macros are OK.`. The executable surface is concentrated in main. DejaGnu metadata narrows the contract with dg-do: run.

## Important APIs/Data Structures
- Function definitions under test: main.
- Declared helper or external entry points: abort, strstr, strcmp.
- Preprocessor helpers or probe macros: LINE.

## Control Flow
Control reaches the interesting behavior through main. Visible control constructs include 9 `if` occurrences, 1 `return`. Failure funnels through `abort` or `__builtin_abort`, giving run-mode tests a hard failure oracle.

## Dependencies
- Header dependencies: "builtins.h".
- Library-facing calls visible in the source: abort, strcmp.
- Harness dependencies from directives: dg-do: run.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `run` selecting the primary phase under test. A local `main` function makes the testcase self-driving, so no external driver is needed beyond the harness. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/builtins.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Preprocessor regressions are often whitespace-, spelling-, or header-search-sensitive, so tiny lexer changes can invalidate the expected token stream.

## Test/Build Signals
Build/test signal summary: 54 source lines, 972 bytes, 1 directive categories, harness mode `run`. The file carries its own driver entry point, so successful execution or link completion is a direct signal. Any violated runtime invariant ends in `abort`, which supplies a crisp failure mode for run tests.
