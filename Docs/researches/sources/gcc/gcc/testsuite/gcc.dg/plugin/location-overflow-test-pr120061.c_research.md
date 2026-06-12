# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/location-overflow-test-pr120061.c

## Purpose
This is the driver for PR preprocessor/120061. It checks that `__LINE__` accounting stays correct after nested includes when the location overflow plugin sets an extremely large base location.

## Important APIs/Data Structures
The key elements are the include of `location-overflow-test-pr120061-1.h`, the trailing `static_assert(__LINE__ == 5, "")`, and the plugin argument `0x61000000`. The output file `location-overflow-test-pr120061.i` is scanned for the preserved assertion text.

## Control Flow
Preprocessing starts in the `.c` file, enters `-1.h`, which enters `-2.h`, then returns to the `.c` file where the `static_assert` fires on line 5. The test ensures that huge synthetic locations do not perturb the logical line numbers seen by macro expansion.

## Dependencies
It depends on the two helper headers, C23 `static_assert`, and `location_overflow_plugin.cc`. `-nostdinc` keeps the include environment minimal and deterministic.

## Integration Points
This source is the top-level integration point for the PR120061 header chain and plugin configuration. Its final `scan-file` directive provides the stable oracle used by the testsuite.

## Risks
The regression is inherently line-number sensitive, so even whitespace churn can break it. It also assumes the chosen plugin argument remains a valid reproducer for the historical bug.

## Test/Build Signals
Success means preprocessing completes and the generated `.i` contains the expected `static_assert` relationship with line value 5. There is no runtime execution.

