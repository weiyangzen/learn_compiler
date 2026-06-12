# Research: sources/cmake/Utilities/cmpdcurses/wincon/pdcdisp.c

## Purpose
Implements the Windows console display backend for line transformation and cursor movement. It converts `chtype` cells from the virtual screen into either ANSI escape output or direct `WriteConsoleOutput` packets.

## Important APIs/Data Structures
Key functions are `PDC_gotoyx()`, `PDC_transform_line()`, `PDC_blink_text()`, and backend helpers `_set_ansi_color()`, `_new_packet()`, and `PDC_doupdate()`. Important global/backend state includes `pdc_last_blink`, `blinked_off`, `in_italic`, ANSI mode flags, color maps, `pdc_con_out`, and `SP->termattrs`.

## Control Flow
`PDC_transform_line()` scans a changed line segment, groups contiguous cells by matching attribute bundle (excluding `A_ALTCHARSET`), and emits each run through `_new_packet()`. `_new_packet()` resolves the color pair, handles reverse/bold/blink effects, chooses ANSI or non-ANSI output mode, maps ACS glyphs when necessary, optionally blanks blinking text when blink is currently “off,” and writes the run either with `WriteConsole[A/W]` or `WriteConsoleOutput`. `_set_ansi_color()` lazily emits ANSI SGR codes when color or italic/underline state changes. `PDC_blink_text()` toggles the global blink phase and redraws only blinking segments, while `PDC_gotoyx()` directly repositions the console cursor.

## Dependencies
Depends on Windows console APIs, color-pair lookup through `pair_content()`, ACS maps from the common backend tables, and global backend variables declared elsewhere in the wincon port. It is called from `refresh.c` through `PDC_transform_line()`/`PDC_doupdate()`.

## Integration Points
This file is the final rendering stage for the generic refresh pipeline on the Windows console backend. Its interpretation of attributes like `A_REVERSE`, `A_BLINK`, `A_UNDERLINE`, `A_LEFT`, `A_RIGHT`, and `A_ALTCHARSET` must align with how frontend modules populate cells.

## Risks
ANSI and non-ANSI paths have different capabilities and edge cases; for example, the ANSI path special-cases the bottom-right cell to avoid console scrolling. Blink rendering is simulated by periodically repainting blinking segments, so timing and cursor visibility interactions matter. Any mismatch between color-pair initialization and backend mapping arrays can produce incorrect display output.

## Test/Build Signals
Backend tests should cover ANSI and non-ANSI modes, ACS line-drawing output, reverse/bold/blink/underline handling, bottom-right-cell rendering, and color pairs above the basic 16-color range. `PDC_doupdate()` is empty here, which is itself a signal that line transformation does the real work on this backend.
