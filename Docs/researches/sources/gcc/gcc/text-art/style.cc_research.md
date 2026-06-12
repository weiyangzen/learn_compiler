# Research: sources/gcc/gcc/text-art/style.cc

## Purpose
Implements style transitions, ANSI color emission, and hyperlink support for text-art output.

## Important APIs/Data Structures
Key data types include text_art. Important member-function surfaces include set_style_url, print_sgr, print_changes, get_style_from_color_cap_name, style_manager, get_or_create_id, find, distance. Notable direct dependencies include config.h, system.h, coretypes.h, pretty-print.h, intl.h, selftest.h, text-art/selftests.h, text-art/types.h.

## Control Flow
The translation unit also registers selftests under `CHECKING_P`, so part of its control flow is dedicated to executable golden tests.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to config.h, system.h, coretypes.h, pretty-print.h, intl.h, selftest.h, text-art/selftests.h, text-art/types.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are assertion-backed invariants, style-state synchronization and terminal escape semantics. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
Checking builds exercise selftests such as text_art_style_cc_tests.
