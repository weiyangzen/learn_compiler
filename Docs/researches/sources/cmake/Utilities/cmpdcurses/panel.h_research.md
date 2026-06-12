# Research: sources/cmake/Utilities/cmpdcurses/panel.h

## Purpose
`panel.h` declares the vendored PDCurses panel extension API, which provides Z-ordered window stacking abstractions on top of curses `WINDOW` objects.

## Important APIs/Data Structures
- `PANELOBS`: links a panel to an obscuring panel above it.
- `PANEL`: stores:
  - the associated `WINDOW *`
  - cached window bounds (`wstarty`, `wendy`, `wstartx`, `wendx`)
  - neighbors in the stacking order (`below`, `above`)
  - caller `user` pointer
  - linked list of obscuring panels
- API surface:
  - lifecycle/visibility: `new_panel`, `del_panel`, `show_panel`, `hide_panel`
  - ordering: `top_panel`, `bottom_panel`, `panel_above`, `panel_below`
  - movement/replacement: `move_panel`, `replace_panel`
  - metadata: `panel_hidden`, `panel_userptr`, `set_panel_userptr`, `panel_window`
  - rendering update: `update_panels`

## Control Flow
The header is declarative, but the structs imply the control model: panels are arranged in a doubly linked stack, with additional obscuring relationships for partial overlap. `update_panels` is the synchronization point that presumably reapplies this stacking information to the underlying windows before refresh.

## Dependencies
- Includes the public `curses.h`.
- Uses `PDCEX` for symbol export visibility.

## Integration Points
- Consumers that need layered windows include `panel.h` alongside `curses.h`.
- The actual implementation is listed in `pdcurses/panel.c` by the library CMake file.

## Risks
- Struct definitions are public, so ABI and source compatibility depend on these fields remaining stable.
- The presence of both adjacency links and obscuring lists suggests nontrivial update invariants; implementation bugs could corrupt stacking relationships.

## Test/Build Signals
- Build verification is simple header/prototype compatibility.
- Functional tests would need to validate stacking order, hide/show behavior, motion updates, and user-pointer persistence.
