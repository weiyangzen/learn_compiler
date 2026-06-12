# Research: sources/gcc/gcc/text-art/widget.h

## Purpose
Declares the abstract widget hierarchy used across text-art layouts.

## Important APIs/Data Structures
Key data types include widget, wrapper_widget, container_widget, vbox_widget, leaf_widget, text_widget, canvas_widget. Important member-function surfaces include coord_t, size_t, move. Notable direct dependencies include text-art/canvas.h, text-art/table.h.

## Control Flow
The header mainly declares types, contracts, and inline helpers; detailed control flow lives in the corresponding implementation files or in downstream callers.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to text-art/canvas.h, text-art/table.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are two-phase size/allocation contracts. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
For headers, the primary signal is successful compilation and linkage of downstream translation units.
