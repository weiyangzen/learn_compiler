# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/mi6.c

## Purpose
This file is a GCC `gcc.dg` testcase for traditional-cpp compatibility, old preprocessor directives, and legacy macro expansion behavior. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Another test case for over-eager multiple include optimization, where the leading "#if !defined" expression is obtained partially, or wholly, from macros. Neil Booth, 30 Sep 2001.`. The executable surface is concentrated in main. DejaGnu metadata narrows the contract with dg-do: compile.

## Important APIs/Data Structures
- Function definitions under test: main.
- Declared helper or external entry points: abort.
- Preprocessor helpers or probe macros: EMPTYL, EMPTYR, NOT, DEFINED, NOT_DEFINED, guard, and 1 more.

## Control Flow
Control reaches the interesting behavior through main. Visible control constructs include 3 `if` occurrences, 1 `for`, 1 `case`, 1 `return`. Failure funnels through `abort` or `__builtin_abort`, giving run-mode tests a hard failure oracle.

## Dependencies
- Header dependencies: "mi6a.h", "mi6b.h", "mi6c.h", "mi6d.h", "mi6e.h".
- Library-facing calls visible in the source: abort.
- Harness dependencies from directives: dg-do: compile.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. A local `main` function makes the testcase self-driving, so no external driver is needed beyond the harness. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/mi6.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Preprocessor regressions are often whitespace-, spelling-, or header-search-sensitive, so tiny lexer changes can invalidate the expected token stream.

## Test/Build Signals
Build/test signal summary: 61 source lines, 1378 bytes, 1 directive categories, harness mode `compile`. The file carries its own driver entry point, so successful execution or link completion is a direct signal. Any violated runtime invariant ends in `abort`, which supplies a crisp failure mode for run tests.
