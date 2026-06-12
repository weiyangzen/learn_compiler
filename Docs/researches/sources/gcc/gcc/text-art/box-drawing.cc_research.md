# Research: sources/gcc/gcc/text-art/box-drawing.cc

## Purpose
Implements procedural lookup of Unicode box-drawing characters from abstract direction sets.

## Important APIs/Data Structures
Important member-function surfaces include get_box_drawing_char, directions. Notable direct dependencies include config.h, system.h, coretypes.h, text-art/box-drawing.h, selftest.h, text-art/selftests.h, text-art/box-drawing-chars.inc.

## Control Flow
The translation unit also registers selftests under `CHECKING_P`, so part of its control flow is dedicated to executable golden tests.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to config.h, system.h, coretypes.h, text-art/box-drawing.h, selftest.h, text-art/selftests.h, text-art/box-drawing-chars.inc.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are assertion-backed invariants. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
Checking builds exercise selftests such as text_art_box_drawing_cc_tests.
