# Research: sources/gcc/gcc/m2/gm2-gcc/m2color.def

## Purpose
`m2color.def` declares the Modula-2-facing interface to GCC diagnostic colorization and quotation helpers. It allows GM2 code to request GCC-standard color escapes by semantic name.

## Important APIs/Data Structures
- Type alias: `PtrToChar = POINTER TO CHAR`.
- Color APIs: `colorize_start(show_color, name, _name_high)` and `colorize_stop(show_color)`.
- Quote helpers: `open_quote`, `close_quote`.
- The comment documents supported color names such as `error`, `warning`, `note`, `quote`, and diff/fixit classes.

## Control Flow
The interface is a straightforward request/response surface:
1. Ask for starting escape sequences for a named GCC diagnostic color.
2. Emit text.
3. Ask for stop sequences.
4. Use quote helpers when building human-facing diagnostics.

## Dependencies
- Imports `SYSTEM.ADDRESS`.
- Backed by GCC diagnostic-color support through the C implementation.

## Integration Points
- Intended for diagnostic rendering modules that want consistency with GCC’s own color categories and quote style.
- The `_name_high` parameter reflects Modula-2 string interop details when passing a name buffer into C.

## Risks
- Returned pointers are foreign strings with external lifetime.
- The supported color-name vocabulary is documented in comments, not enforced by types.

## Test/Build Signals
- Interface compatibility with `m2color.cc` and `m2color.h` is required.
- Good regression tests would verify color category mapping and host-dependent quote rendering.
