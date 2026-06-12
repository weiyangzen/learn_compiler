# Research: sources/gcc/gcc/text-art/selftests.cc

## Purpose
Aggregates text-art selftests and shared canvas assertion helpers.

## Important APIs/Data Structures
Important member-function surfaces include text_art_tests, assert_canvas_streq. Notable direct dependencies include config.h, system.h, coretypes.h, selftest.h, pretty-print.h, text-art/selftests.h, text-art/canvas.h.

## Control Flow
The translation unit also registers selftests under `CHECKING_P`, so part of its control flow is dedicated to executable golden tests. Final output is routed through GCC's `pretty_printer` interface rather than ad hoc streams.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to config.h, system.h, coretypes.h, selftest.h, pretty-print.h, text-art/selftests.h, text-art/canvas.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are assertion-backed invariants. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
Checking builds exercise selftests such as text_art_style_cc_tests, text_art_styled_string_cc_tests, text_art_box_drawing_cc_tests, text_art_canvas_cc_tests, text_art_ruler_cc_tests, text_art_table_cc_tests, text_art_widget_cc_tests, text_art_tree_widget_cc_tests.
