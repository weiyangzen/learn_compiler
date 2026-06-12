# Research: sources/gcc/gcc/text-art/selftests.h

## Purpose
Declares text-art selftest entry points and assertion macros.

## Important APIs/Data Structures
Key data types include canvas. Important callable entry points include text_art_box_drawing_cc_tests, text_art_canvas_cc_tests, text_art_ruler_cc_tests, text_art_style_cc_tests, text_art_styled_string_cc_tests, text_art_table_cc_tests, text_art_tree_widget_cc_tests, text_art_widget_cc_tests.

## Control Flow
The header mainly declares types, contracts, and inline helpers; detailed control flow lives in the corresponding implementation files or in downstream callers.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are assertion-backed invariants. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
Checking builds exercise selftests such as text_art_box_drawing_cc_tests, text_art_canvas_cc_tests, text_art_ruler_cc_tests, text_art_style_cc_tests, text_art_styled_string_cc_tests, text_art_table_cc_tests, text_art_tree_widget_cc_tests, text_art_widget_cc_tests. For headers, the primary signal is successful compilation and linkage of downstream translation units.
