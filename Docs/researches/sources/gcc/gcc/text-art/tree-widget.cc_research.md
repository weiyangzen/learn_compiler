# Research: sources/gcc/gcc/text-art/tree-widget.cc

## Purpose
Implements a widget specialized for tree diagrams with connector drawing.

## Important APIs/Data Structures
Key data types include text_art. Important member-function surfaces include make, move, from_fmt, from_fmt_va, get_desc, calc_req_size, max, update_child_alloc_rects. Notable direct dependencies include config.h, system.h, coretypes.h, pretty-print.h, selftest.h, text-art/selftests.h, text-art/tree-widget.h, text-art/dump-widget-info.h.

## Control Flow
The translation unit also registers selftests under `CHECKING_P`, so part of its control flow is dedicated to executable golden tests. At runtime it participates in a paint-style flow where geometry is computed first and then rendered into a canvas. It follows the subsystem's two-phase sizing/allocation pattern before painting.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to config.h, system.h, coretypes.h, pretty-print.h, selftest.h, text-art/selftests.h, text-art/tree-widget.h, text-art/dump-widget-info.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are two-phase size/allocation contracts. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
Checking builds exercise selftests such as text_art_tree_widget_cc_tests.
