# Research: sources/cmake/Utilities/cmpdcurses/wincon/pdcwin.h

## Purpose
This header is the narrow WinCon backend bridge between Windows headers and the shared PDCurses internals. It centralizes platform includes, declares backend-global state, and exposes the WinCon color record type.

## Important APIs/Data Structures
- `PDCCOLOR`: stores RGB values and a `mapped` flag for logical colors beyond the console's native table.
- Global declarations for `pdc_color`, `pdc_con_out`, `pdc_con_in`, `pdc_quick_edit`, `pdc_last_blink`, `pdc_curstoreal`, `pdc_curstoansi`, `pdc_oldf`, `pdc_oldb`, `pdc_oldu`, `pdc_conemu`, `pdc_wt`, and `pdc_ansi`.
- `PDC_blink_text()`: rendering hook declared for cross-file use.

## Control Flow
This file has no executable control flow. Its main logic is preprocessing: if `PDC_WIDE` is enabled without `UNICODE`, it forces `UNICODE`, defines `WIN32_LEAN_AND_MEAN`, includes `windows.h`, and then brings in `curspriv.h` after undefining the Windows `MOUSE_MOVED` symbol to avoid a macro collision with curses names.

## Dependencies
- Win32 SDK via `windows.h`.
- Shared PDCurses internals via `curspriv.h`.
- Compiler-specific warning suppression for MSVC through `_CRT_SECURE_NO_DEPRECATE`.

## Integration Points
- Included by the WinCon backend `.c` files as their common ABI boundary.
- Publishes the global variables that let keyboard, screen, utility, and rendering units share console state without duplicating declarations.

## Risks
- Global-state design makes initialization ordering important across backend translation units.
- Undefining `MOUSE_MOVED` is necessary for compatibility but highlights name collisions between Win32 and curses namespaces.
- The header exposes backend globals broadly, so accidental cross-unit coupling is easy.

## Test/Build Signals
- The primary signal is compile-time: successful inclusion proves Win32 and PDCurses headers coexist under the expected macro configuration.
- No standalone tests are attached to this header.
