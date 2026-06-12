# Research: sources/cmake/Source/CursesDialog/cmCursesColor.cxx

## Purpose
Implements color-pair initialization and environment-driven color overrides for the curses UI.

## Important APIs/Data Structures
- `HasColors` reports whether default-color support is compiled in and available at runtime.
- `InitColors` initializes the color pairs used by boolean, string, path, and choice widgets when curses supports default colors.
- `GetColor` parses the `CCMAKE_COLORS` environment variable once and returns the configured or fallback color for a given semantic id.

## Control Flow
- At startup the UI calls `InitColors`, which checks color capability and registers the predefined curses color pairs.
- `GetColor` lazily parses `CCMAKE_COLORS` into an in-memory map on first use, then serves lookups for later color-pair initialization.

## Dependencies
- Depends on curses APIs, `cmsys/String.h`, environment access, and the compile-time `HAVE_CURSES_USE_DEFAULT_COLORS` definition set by the build system.

## Integration Points
- Used by the `ccmake` startup path and by widgets that want semantic color coding rather than raw curses constants.

## Risks
- Color behavior depends on both compile-time curses capability detection and runtime terminal support.
- The `CCMAKE_COLORS` parser is intentionally lightweight and can reject malformed override strings silently by falling back to defaults.

## Test/Build Signals
- Signals are visual: whether the UI picks up colors at all, whether overrides apply, and whether widgets render with the intended semantic palette.
