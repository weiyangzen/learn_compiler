# Research: sources/distcc/include_server/test_data/dfoo/stat_triggers.h

## Purpose
Provides an empty header target for tests that care about filesystem probes and stat-cache behavior more than preprocessing semantics.

## Important APIs/Data Structures
No declarations or macros are present.

## Control Flow
Including the file produces no semantic changes but still forces lookup, open, and stat activity in the include machinery.

## Dependencies
None internally.

## Integration Points
Used with `stat_triggers.c`-style fixtures to isolate whether the include server is correctly caching empty-header lookups and file metadata.

## Risks
A test that only checks compilation output may miss repeated or redundant filesystem work because the file contributes no content.

## Test/Build Signals
Its value is operational: file touches and cache counters, not generated symbols.
