# Research: sources/cmake/Utilities/cmpdcurses/curspriv.h

## Purpose
`curspriv.h` is the private internal companion header for the vendored PDCurses implementation. It turns on `CURSES_LIBRARY`, includes the public `curses.h`, and adds internal structs, flags, macros, and cross-module/platform function declarations needed by PDCurses source files.

## Important APIs/Data Structures
- `RIPPEDOFFLINE`: stores a ripped-off line number and init callback.
- Internal window flags: `_SUBWIN`, `_PAD`, `_SUBPAD`.
- Internal constants: `_NO_CHANGE`, erase/delete control characters, click periods, color limits, input buffer sizes.
- Platform hook declarations such as `PDC_beep`, `PDC_doupdate`, `PDC_scr_open`, `PDC_transform_line`, `PDC_get_key`, `PDC_resize_screen`, `PDC_sysname`.
- Cross-module helpers: `PDC_init_atrtab`, `PDC_makenew`, `PDC_makelines`, `PDC_sync`, `PDC_slk_initialize`, and optional wide-character conversion helpers.
- Logging macro `PDC_LOG` toggled by `PDCDEBUG`.
- Utility macros `max`, `min`, and `DIVROUND`.

## Control Flow
This header establishes the private service boundaries within PDCurses. Public APIs implemented in `pdcurses/*.c` call into backend hooks declared here for screen I/O, keyboard, mouse, color, and timing behavior. Internal refresh and synchronization logic also depends on helpers declared here. The `PDC_LOG` macro gates trace output at call sites across implementation files when debug builds are enabled.

## Dependencies
- Defines `CURSES_LIBRARY` then includes `curses.h`.
- Optional compiler feature checks define `HAVE_VSSCANF` and `HAVE_VSNPRINTF`.

## Integration Points
- Included directly by implementation files like `addch.c`, `attr.c`, `beep.c`, and `bkgd.c`.
- Bridges portable core code in `pdcurses/` to platform-specific backend files under `wincon/`.

## Risks
- This header mixes portability shims, backend contracts, and internal constants; changing it can ripple widely through the library.
- Several symbols are intentionally internal-only. Accidentally exposing or depending on them in application code would create brittle coupling.
- The `max`/`min` macro definitions can conflict with external headers if inclusion order changes.

## Test/Build Signals
- Because nearly every implementation file includes it, compile failures here are immediate and broad.
- Debug logging support provides a built-in diagnostic path for runtime testing.
- Backend hook declarations are a strong signal that platform integration tests matter as much as unit tests.
