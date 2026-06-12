# Research: sources/gcc/gcc/analyzer/record-layout.h

## Purpose
`record-layout.h` declares a compact representation of a record type's bit layout, broken into real fields and synthetic padding segments.

## Important APIs/data structures
- `record_layout::item`:
  - stores a `bit_range`,
  - records the associated field,
  - marks whether the item is actual field storage or padding after that field.
- `record_layout` APIs:
  - constructor from `RECORD_TYPE`,
  - dump helpers,
  - `get_item_at`,
  - iteration over items via `begin()`/`end()`.

## Control flow
- The header exposes a read-mostly container: construct once from a record type, then iterate or query by bit offset.
- `maybe_pad_to` is private, reinforcing that padding insertion is an implementation detail rather than a caller responsibility.

## Dependencies
- Depends on `analyzer/store.h` for `bit_range`, `bit_offset_t`, and related storage-layout types.

## Integration points
- Gives higher-level analyzer code a way to translate raw offsets into field-or-padding descriptions.
- The inline `item::dump_to_pp` format is suitable for diagnostics and developer debugging.

## Risks
- Stores raw `const_tree` pointers for fields, so lifetime relies on GCC tree stability.
- The abstraction is specific to `RECORD_TYPE`; callers need separate handling for arrays, unions, and other aggregate types.

## Test/build signals
- Declaration-only file; operational behavior lives in `record-layout.cc`.
