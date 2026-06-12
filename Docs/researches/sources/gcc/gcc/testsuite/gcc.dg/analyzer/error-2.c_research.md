# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/error-2.c

## Purpose
This file is a GCC analyzer testsuite input focused on format-string attribute modeling, including null-termination and uninitialized-buffer checks. The expected signal is expressed through diagnostics such as `"NULL"`.

## Important APIs/Data Structures
Named data structures/types: `typedef size_t`. Notable called APIs/builtins: `free`, `strdup`, `malloc`, `strlen`, `__nonnull__`, `error`, `__format__`, `error_at_line`, `read_whole_file`, `read_error_file`.

## Control Flow
Control flow uses 3 `if` constructs to force distinct analyzer states. Resource-release calls are intentionally placed on only some paths so the analyzer must distinguish safe and leaking executions.

## Dependencies
The file is largely self-contained and depends mainly on the analyzer-aware testsuite harness.

## Integration Points
DejaGnu expectations are attached inline through `dg-bogus` directives.

## Risks
`dg-bogus` expectations mean over-reporting is a first-class failure mode. Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
dg-bogus: `"NULL"`.
