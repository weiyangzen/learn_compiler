# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c23-elifdef-1.c

## Purpose
This preprocessing test validates correct support for the new C23 directives `#elifdef` and `#elifndef`. It covers both successful selection behavior and the rule that, like `#elif`, syntax after a previously selected group may be relaxed because the directive is in skipped source.

## Important APIs/Data Structures
The file uses DejaGnu directives for preprocess-only execution with `-std=c23 -pedantic-errors`. The important mechanisms are simple macros `A`, `B`, `M1`, and `M2`, ordinary `#if` blocks, the new `#elifdef` and `#elifndef` directives, and `#error` as the failure signal. There are no runtime structures or functions.

## Control Flow
Control flow is entirely preprocessor-driven. The file first defines `A` and undefines `B`, then uses `#if 0` blocks followed by `#elifdef A` and `#elifndef B` to define `M1` and `M2`. Subsequent `#if M1 != 1` and `#if M2 != 2` assertions verify that the expected branch was selected. Additional blocks confirm that `#else` is skipped when the `#elifdef` or `#elifndef` condition succeeds. The final two tests place malformed trailing tokens after `#elifdef` and `#elifndef` in branches following `#if 1`, documenting that skipped trailing syntax should not be rejected.

## Dependencies
The file depends on GCC's preprocessor implementing C23 conditional directives and DejaGnu interpreting `#error` as test failure. It has no header or source dependencies.

## Integration Points
This test connects new C23 directive parsing with conditional-group state management. It checks both macro-definedness queries and the bookkeeping that determines whether a branch is active, skipped, or already satisfied.

## Risks
Because the file relies on subtle skipped-source behavior, parser refactoring around directive tokenization could break it even if ordinary `#elifdef` functionality still works. The correctness signal is also indirect, since macro values rather than emitted preprocessed text are used to prove branch selection.

## Test/Build Signals
Success is a preprocess-only run with no errors under `-std=c23 -pedantic-errors`. Any emitted `#error`, rejected `#elifdef` or `#elifndef`, or failure to tolerate junk tokens in skipped directives would fail the test.
