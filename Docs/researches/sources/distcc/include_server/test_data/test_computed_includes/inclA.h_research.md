# Research: sources/distcc/include_server/test_data/test_computed_includes/inclA.h

## Purpose
Defines the alternate message macro for the second computed-include sample. It lets the test harness distinguish whether `srcA.c` resolved the intended header branch.

## Important APIs/Data Structures
- Defines `MSG` as `"hello A"`.
- Contains no include guards, declarations, or executable code.

## Control Flow
No local control flow. The header is selected when `srcA.c` defines `INCL` as `"inclA.h"`, and its macro value is later consumed by `printf` in `main`.

## Dependencies
Reached indirectly through `helper.c`.
- Otherwise self-contained.

## Integration Points
Complements `incl.h` by providing a different observable macro value under the same `#include INCL` mechanism.
- Helps confirm that the include server tracks macro values rather than only directive shape.

## Risks
As with `incl.h`, multiple inclusion would redefine `MSG`, but the fixture is intentionally single-use.
- If tooling caches `helper.c` without accounting for the including macro environment, it may associate this header with the wrong translation unit.

## Test/Build Signals
Provides a distinct runtime output string, making computed-include selection easy to verify.
- Its value is a compact regression signal for translation-unit-specific macro environments.
