# Research: sources/gcc/gcc/config/mingw/msformat-c.cc

## Purpose
This file defines MinGW-specific format-attribute semantics for `ms_printf`, `ms_scanf`, and `ms_strftime`, plus override mappings from standard format attributes to the Microsoft-compatible variants.

## Important APIs/Data Structures
- Length tables: `ms_printf_length_specs`.
- Flag descriptors and incompatibility tables: `ms_printf_flag_specs`, `ms_printf_flag_pairs`, `ms_scanf_flag_specs`, `ms_scanf_flag_pairs`, `ms_strftime_flag_specs`, `ms_strftime_flag_pairs`.
- Conversion-spec tables: `ms_print_char_table`, `ms_scan_char_table`, `ms_time_char_table`.
- Exported format descriptors: `mingw_format_attributes`.
- Attribute override table: `mingw_format_attribute_overrides`.
- Optional target hook init: `TARGET_OVERRIDES_FORMAT_INIT()` mutates the standards level for `I32`, `I64`, and `I` based on `warn_pedantic_ms_format`.

## Control Flow
The C-family format checker consumes the exported tables to parse and validate format strings. If the target defines `TARGET_OVERRIDES_FORMAT_INIT`, startup code calls the init hook, which relaxes or tightens acceptance of Microsoft length modifiers depending on pedantic-warning settings.

## Dependencies
- Depends on GCC's C-family format-checking infrastructure from `c-family/c-format.h`.
- Uses internationalized diagnostic strings via `N_()` and target state via `warn_pedantic_ms_format`.

## Integration Points
- Integrates directly with `-Wformat` handling for MinGW targets.
- Rebinds standard attribute names (`printf`, `scanf`, `strftime`) to MinGW's Microsoft-compatible format descriptions through the override table.

## Risks
- The tables are data-heavy and easy to desynchronize; a single incorrect flag or type-code entry changes diagnostics behavior.
- The file blends C89, C99, and extension semantics, so pedantic behavior depends on the init hook mutating shared table entries correctly.
- Because overrides are global, mistakes affect every source file using these attributes on the target.

## Test/Build Signals
Relevant signals are `-Wformat` tests for Microsoft length modifiers and conversion rules, especially with `-Wpedantic-ms-format`, plus successful compilation of the target-specific format-checking tables.
