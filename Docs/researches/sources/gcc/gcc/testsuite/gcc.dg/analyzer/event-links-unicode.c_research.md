# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/event-links-unicode.c

## Purpose
This file is a GCC analyzer testsuite input focused on rendering of inline event-link diagnostics for analyzer paths under different output modes. It encodes the scenario through `test`. The expected signal is expressed through diagnostics such as `"double-'free' of 'p'"`.

## Important APIs/Data Structures
Defined functions: `test`. Notable called APIs/builtins: `__builtin_free`.

## Control Flow
One defined entry point (`test`) carries the entire scenario. Control flow uses 1 `if` construct, 1 `switch` construct to force distinct analyzer states. Resource-release calls are intentionally placed on only some paths so the analyzer must distinguish safe and leaking executions.

## Dependencies
Build behavior depends on explicit options: `"-fdiagnostics-path-format=inline-events"`; `"-fdiagnostics-show-line-numbers"`; `"-fdiagnostics-show-caret"`; `"-fdiagnostics-show-event-links"`; `"-fdiagnostics-text-art-charset=unicode"`.

## Integration Points
DejaGnu expectations are attached inline through `dg-warning` directives.

## Risks
Primary regression risk is loss of precision around double free/close, path/debug output, which would show up as missing warnings, changed note paths, or new false positives. Diagnostic formatting is part of the asserted behavior, so presentation-only changes can legitimately fail the test.

## Test/Build Signals
dg-additional-options: `"-fdiagnostics-path-format=inline-events"`; `"-fdiagnostics-show-line-numbers"`; `"-fdiagnostics-show-caret"`; `"-fdiagnostics-show-event-links"`; `"-fdiagnostics-text-art-charset=unicode"`. dg-warning: `"double-'free' of 'p'"`. dg-enable-nn-line-numbers: `""`.
