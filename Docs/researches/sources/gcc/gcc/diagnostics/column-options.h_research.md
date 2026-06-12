# Research: sources/gcc/gcc/diagnostics/column-options.h

## Purpose
Packages the knobs that determine what a diagnostic “column” means: byte vs display units, origin offset, and tab width.

## Important APIs/Data Structures
`diagnostics::column_options` stores `m_column_unit`, `m_column_origin`, and `m_tabstop`, and exposes `convert_column(file_cache &, expanded_location) const`.

## Control Flow
The struct is copied into `column_policy` and used whenever a physical location must become printable text or parseable fix-it coordinates. Conversion first normalizes byte-based line-map columns into the chosen unit, then shifts by the requested origin.

## Dependencies
Requires `file_cache` and `expanded_location`, plus the enums from `context-options.h`.

## Integration Points
Owned by `diagnostics::context`, consumed by `column_policy`, locus formatting, and parseable-fixit printing in `context.cc`. Frontend options such as `-fdiagnostics-column-unit`, `-fdiagnostics-column-origin`, and `-ftabstop` map naturally onto these fields.

## Risks
Display-column computation depends on file contents and tab expansion, so stale or missing file-cache data can skew results. The split between stored 1-based byte columns and user-facing converted columns is easy to misuse if callers bypass `convert_column`.

## Test/Build Signals
No code here, but `context.cc` selftests explicitly validate byte vs display conversions and origin handling, which is the real behavioral contract of this header.
