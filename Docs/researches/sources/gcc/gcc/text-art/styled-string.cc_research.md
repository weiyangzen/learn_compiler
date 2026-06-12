# Research: sources/gcc/gcc/text-art/styled-string.cc

## Purpose
Implements Unicode-aware styled strings and escape-sequence parsing.

## Important APIs/Data Structures
Key data types include for, escape_code_parser, state, text_art. Important member-function surfaces include color, styled_string, from_fmt_va, from_fmt, calc_canvas_width, append, set_url. Notable direct dependencies include config.h, system.h, coretypes.h, pretty-print.h, intl.h, diagnostic.h, selftest.h, text-art/selftests.h.

## Control Flow
The translation unit also registers selftests under `CHECKING_P`, so part of its control flow is dedicated to executable golden tests.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to config.h, system.h, coretypes.h, pretty-print.h, intl.h, diagnostic.h, selftest.h, text-art/selftests.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are assertion-backed invariants, style-state synchronization and terminal escape semantics, UTF-8, combining-character, and hyperlink parsing edge cases. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
Checking builds exercise selftests such as text_art_styled_string_cc_tests.
