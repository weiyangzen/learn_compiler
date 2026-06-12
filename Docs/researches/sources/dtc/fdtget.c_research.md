# Research: sources/dtc/fdtget.c

## Purpose
Implements the `fdtget` utility for reading properties or listing node contents from a compiled device tree blob, with configurable output typing and fallback/default behavior.

## Important APIs/Data Structures
- `enum display_mode` selects showing a property value, listing properties, or listing subnodes.
- `struct display_info` carries type/size preferences, mode, and optional default output text.
- Formatting helpers: `show_cell_list()`, `show_data()`, and `show_data_for_item()`.
- Tree traversal helpers: `list_properties()` and `list_subnodes()`.
- `do_fdtget()` coordinates per-argument lookup and output.

## Control Flow
- `main()` parses `-t`, `-p`, `-l`, and `-d` plus common options, then validates the remaining argument structure.
- `do_fdtget()` reads the blob once, then iterates node/property argument groups.
- For each item it resolves the node path with `fdt_path_offset()`, optionally the property name, and dispatches either property listing, subnode listing, or formatted value printing.
- `show_data()` guesses string versus integer display when the user did not force a type.

## Dependencies
- libfdt for all blob lookups.
- `util.h` for file reading, common option parsing, printable-string detection, and type decoding.

## Integration Points
- Built as a standalone utility through `Makefile.utils`.
- Complements `fdtdump` by offering targeted queries rather than full-blob dumps.

## Risks
- Type guessing can be surprising for mixed or non-standard property payloads.
- `list_subnodes()` manually walks FDT tags and caps nesting at `MAX_LEVEL`, so unusually deep trees return an error instead of streaming indefinitely.
- Missing nodes/properties become either hard failures or default-value output depending on CLI flags, so callers must choose semantics explicitly.

## Test/Build Signals
- Part of the utility compilation path covered by build CI.
- The code has explicit command-line validation and structured error reporting through `fdt_strerror()`, suggesting it is intended for scripting use as well as interactive inspection.
