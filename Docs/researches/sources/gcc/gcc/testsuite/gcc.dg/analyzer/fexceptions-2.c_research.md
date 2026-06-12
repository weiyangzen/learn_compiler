# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/fexceptions-2.c

## Purpose
This file is a GCC analyzer testsuite input focused on interaction between exception assumptions and resource-leak diagnostics. It encodes the scenario through `test`, `test_nothrow`. The expected signal is expressed through diagnostics such as `"leak of 'p'"`; `"leak of 'p'"`.

## Important APIs/Data Structures
Defined functions: `test`, `test_nothrow`. Notable called APIs/builtins: `do_something`, `do_something_nothrow`, `__builtin_malloc`, `__builtin_free`.

## Control Flow
The scenario is split across 2 defined functions, led by `test`, `test_nothrow`. Resource-release calls are intentionally placed on only some paths so the analyzer must distinguish safe and leaking executions.

## Dependencies
Build behavior depends on explicit options: `"-fexceptions -fanalyzer-assume-nothrow"`.

## Integration Points
DejaGnu expectations are attached inline through `dg-bogus` directives.

## Risks
Primary regression risk is loss of precision around resource leak, which would show up as missing warnings, changed note paths, or new false positives. `dg-bogus` expectations mean over-reporting is a first-class failure mode.

## Test/Build Signals
dg-additional-options: `"-fexceptions -fanalyzer-assume-nothrow"`. dg-bogus: `"leak of 'p'"`; `"leak of 'p'"`.
