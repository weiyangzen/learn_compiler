# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/panel.c

## Purpose
Adds depth ordering on top of curses windows via a panel deck. It tracks visible panel stacking, overlap/obscurity relationships, and virtual-screen refresh ordering so overlapping windows repaint correctly without exposing covered regions.

## Important APIs/Data Structures
Main APIs are `new_panel()`, `show_panel()`, `hide_panel()`, `move_panel()`, `replace_panel()`, `top_panel()`, `bottom_panel()`, and `update_panels()`. Global state includes `_bottom_panel`, `_top_panel`, and `_stdscr_pseudo_panel`. Each `PANEL` tracks `win`, `above`, `below`, `wstarty/wstartx/wendy/wendx`, `user`, and a linked list of `PANELOBS` obscuring panels.

## Control Flow
Panel insertion/removal goes through `_panel_link_top()`, `_panel_link_bottom()`, and `_panel_unlink()`, which update the doubly linked deck and then recompute obscurity relationships with `_calculate_obscure()`. `_calculate_obscure()` rebuilds each panel’s list of overlapping panels and calls `_override()` so touched lines in one panel propagate touch markers into obscured panels or the stdscr pseudo-panel. `update_panels()` walks from bottom to top, first propagating overrides, then performs `wnoutrefresh()` on touched stdscr and panels in stacking order.

## Dependencies
Depends on `panel.h`, on touch/refresh helpers such as `touchwin()`, `touchline()`, `is_linetouched()`, `is_wintouched()`, and `wnoutrefresh()`, and on geometry accessors like `getbegyx()`/`getmaxyx()`. It also uses `mvwin()` from the window layer.

## Integration Points
This module is the compositor sitting above plain window refresh. Applications using overlapping windows should call `update_panels()` before `doupdate()` instead of refreshing windows independently. The pseudo-panel for `stdscr` ensures covered areas underneath panels can still be repainted when exposed.

## Risks
Obscurity recalculation is global and potentially expensive because it rebuilds overlap lists across the entire deck after each structural change. The overlap check uses `< wendy/wendx` style bounds, so correctness depends on those extents being maintained consistently after moves or replacement. Memory allocation failure in `_calculate_obscure()` aborts recomputation silently, potentially leaving partial overlap metadata.

## Test/Build Signals
High-value tests include overlapping panel movement, hide/show reorder behavior, user pointer persistence, and correct redraw exposure when top panels move away. `PANEL_DEBUG` provides alternate tracing hooks, which is a useful build-time signal for diagnostics.
