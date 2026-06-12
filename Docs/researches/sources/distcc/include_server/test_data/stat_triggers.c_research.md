# Research: sources/distcc/include_server/test_data/stat_triggers.c

## Purpose
Provides the simplest possible translation unit that includes `stat_triggers.h`, likely to measure lookup and stat side effects.

## Important APIs/Data Structures
Single directive: `#include "stat_triggers.h"`.

## Control Flow
Preprocessing performs one quoted-include lookup and then stops.

## Dependencies
Depends on `stat_triggers.h`, which is intentionally empty in this fixture set.

## Integration Points
Pairs with the empty header to isolate filesystem access and cache behavior from semantic parsing complexity.

## Risks
Because there is no code beyond the include, outcome quality depends entirely on whether the test harness inspects file-system probe counts or dependency lists.

## Test/Build Signals
This is a high-signal minimal probe for stat-cache instrumentation and repeated-include lookup behavior.
