# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c23-trigraphs-2.c

## Purpose
This file verifies the opt-in path for trigraph support in C23 mode. Unlike `c23-trigraphs-1.c`, it enables `-trigraphs` and expects the included test logic to run successfully with trigraph conversion restored.

## Important APIs/Data Structures
The file is intentionally minimal. Its main mechanisms are DejaGnu directives `dg-do run` and `dg-options "-std=c23 -pedantic-errors -trigraphs"`, plus a single `#include "trigraphs.c"`. The included file is the effective body of the test, but this wrapper defines the standards mode and opt-in trigraph flag being validated.

## Control Flow
Control flow is delegated to the included `trigraphs.c` translation-unit fragment. From the wrapper's perspective, the only meaningful flow is that the test must compile, link, and execute under a configuration where trigraphs are explicitly enabled.

## Dependencies
The direct dependency visible in this file is the sibling include `trigraphs.c`, along with GCC's trigraph lexing support and the DejaGnu run harness. Because the worker was instructed to stay within the listed files, the internals of `trigraphs.c` are not analyzed here.

## Integration Points
This wrapper integrates the shared trigraph test body with a specific front-end mode combination. It is valuable because it isolates the mode toggle itself: C23 plus `-trigraphs` should preserve legacy support even though default C23 mode does not.

## Risks
Most behavior is hidden behind the include, so the wrapper alone cannot localize failures inside `trigraphs.c`. It also depends on the runtime environment being able to execute the produced binary, not just compile it.

## Test/Build Signals
Passing behavior is a successful compile, link, and run under `-std=c23 -pedantic-errors -trigraphs`. Any failure indicates either that `-trigraphs` no longer re-enables the expected lexer behavior or that the included shared test body no longer passes in this mode.
