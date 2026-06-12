# Research: sources/gcc/gcc/text-art/theme.cc

## Purpose
Implements ASCII and Unicode theme mappings from semantic cell kinds to glyphs.

## Important APIs/Data Structures
Key data types include theme, ascii_theme, unicode_theme. Important member-function surfaces include paint_y_arrow, coord_t, get_line_art, cell_t, get_cppchar. Notable direct dependencies include config.h, system.h, coretypes.h, pretty-print.h, selftest.h, text-art/selftests.h, text-art/ruler.h, text-art/theme.h.

## Control Flow
Control flow is relatively direct and centers on transforming internal structures into reusable rendering or utility behavior.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to config.h, system.h, coretypes.h, pretty-print.h, selftest.h, text-art/selftests.h, text-art/ruler.h, text-art/theme.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are API contract drift between declarations, implementations, and callers. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
The main signal is successful subsystem compilation and any downstream golden-rendering tests that include this file.
