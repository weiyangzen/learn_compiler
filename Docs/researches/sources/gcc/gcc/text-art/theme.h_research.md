# Research: sources/gcc/gcc/text-art/theme.h

## Purpose
Declares the abstract theme interface and concrete ASCII/Unicode/emoji variants.

## Important APIs/Data Structures
Key data types include theme, cell_kind, y_arrow_dir, ascii_theme, unicode_theme, emoji_theme. Important member-function surfaces include cell_t. Notable direct dependencies include text-art/canvas.h, text-art/box-drawing.h.

## Control Flow
The header mainly declares types, contracts, and inline helpers; detailed control flow lives in the corresponding implementation files or in downstream callers.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to text-art/canvas.h, text-art/box-drawing.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are API contract drift between declarations, implementations, and callers. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
For headers, the primary signal is successful compilation and linkage of downstream translation units.
