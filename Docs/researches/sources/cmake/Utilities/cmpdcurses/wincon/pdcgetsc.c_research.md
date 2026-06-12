# Research: sources/cmake/Utilities/cmpdcurses/wincon/pdcgetsc.c

## Purpose
Provides Windows console queries for cursor shape and visible viewport dimensions. It is a minimal backend helper used during initialization and resize handling.

## Important APIs/Data Structures
Functions are `PDC_get_cursor_mode()`, `PDC_get_rows()`, and `PDC_get_columns()`. They use Win32 `CONSOLE_CURSOR_INFO` and `CONSOLE_SCREEN_BUFFER_INFO` on the backend handle `pdc_con_out`.

## Control Flow
Each function issues a direct Win32 query on `pdc_con_out` and returns the derived field: cursor size from `dwSize`, row count from `srWindow.Bottom - srWindow.Top + 1`, and column count from `srWindow.Right - srWindow.Left + 1`.

## Dependencies
Depends entirely on `pdcwin.h` and a valid `pdc_con_out` console handle established by the wincon backend initialization path. Frontend code in `initscr.c` and `resize_term()` calls these helpers.

## Integration Points
These functions seed `SP->orig_cursor`, `LINES`, and `COLS`, so they influence initial screen geometry, resize behavior, and cursor-restoration semantics. They are backend-specific equivalents of terminal capability queries in other ports.

## Risks
The code does not check Win32 API return values, so failures would leave callers with uninitialized structure contents and undefined dimension values. Reported rows/columns reflect the visible window (`srWindow`), not the full console buffer, which is the intended viewport behavior but important for callers to understand.

## Test/Build Signals
This file is small but important; tests or manual validation should confirm viewport-based dimensions and cursor-mode reporting on the target Windows console environment. Initialization bugs elsewhere often manifest first through bad values returned here.
