# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/location-overflow-test-pr83173.h

## Purpose
This wrapper header is the include hub for the PR83173 preprocessor regression. It gathers the two once-only helper headers so the top-level source can trigger their line-marker behavior through a single include.

## Important APIs/Data Structures
The file contains only two `#include` directives for `location-overflow-test-pr83173-1.h` and `location-overflow-test-pr83173-2.h`. Its significance is the include ordering and resulting preprocessor state, not a runtime API.

## Control Flow
When the top-level test includes this file, control enters `-1.h`, returns, enters `-2.h`, and then returns to the caller. The wrapper introduces no code of its own.

## Dependencies
It depends on both helper headers and the outer preprocessing test harness. There are no additional compiler or library dependencies.

## Integration Points
This header is the glue layer for the PR83173 regression. Without it, the top-level test would not reproduce the exact nested include pattern the scans are checking.

## Risks
Changing include order or adding content can alter the emitted line markers and invalidate the top-level expectations. The file should be treated as test structure rather than reusable header code.

## Test/Build Signals
It has no standalone signal; correctness is inferred from the top-level preprocessed output checks.

