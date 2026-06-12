# Research: sources/distcc/include_server/test_data/stat_triggers.h

## Purpose
Acts as an empty header companion for `stat_triggers.c`.

## Important APIs/Data Structures
No declarations or directives.

## Control Flow
When included, it terminates preprocessing work immediately after successful lookup/open.

## Dependencies
None.

## Integration Points
Used to separate “header found and touched” behavior from any semantic effect, making it suitable for stat-trigger tests.

## Risks
The absence of content means tests must examine dependency tracking or stat counters instead of compiled symbols.

## Test/Build Signals
Its existence, not its contents, is the meaningful test signal.
