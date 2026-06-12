# Research: sources/gcc/gcc/analyzer/record-layout.cc

## Purpose
`record-layout.cc` materializes the layout of a `RECORD_TYPE` as a linear sequence of field and padding items, allowing analyzer code to reason about which part of a record occupies a given bit offset.

## Important APIs/data structures
- `record_layout`: owns `auto_vec<item> m_items`.
- `record_layout::item` stores:
  - `bit_range m_bit_range`,
  - `const_tree m_field`,
  - `bool m_is_padding`.
- Key methods:
  - constructor from `record_type`,
  - `dump_to_pp` / `dump`,
  - `get_item_at`,
  - private `maybe_pad_to`.

## Control flow
- The constructor walks `TYPE_FIELDS(record_type)` and only processes `FIELD_DECL`s.
- For each field:
  1. compute bit position and bit size,
  2. insert a padding item if there is a gap after the previous item,
  3. add the field item.
- After all fields, it optionally adds trailing padding up to the full record size.
- `get_item_at` linearly scans items to find the one containing the requested bit offset.

## Dependencies
- Uses GCC tree layout helpers such as `int_bit_position` and `int_size_in_bits`.
- Depends on `record-layout.h` and analyzer `store.h` for `bit_range` types.

## Integration points
- Useful for mapping low-level record offsets back to fields or padding during memory-layout analysis.
- Dump support makes it practical for debugging byte/bit-oriented analyzer behavior around structs.

## Risks
- Ignores non-`FIELD_DECL` entries in `TYPE_FIELDS`, which is probably intentional but worth remembering for unusual record layouts.
- `get_item_at` is linear in item count; acceptable for typical structs, but it is not indexed.
- Padding items are anchored to the preceding field, which is good for diagnostics but can be semantically surprising if consumers expect anonymous padding.

## Test/build signals
- Built under `ENABLE_ANALYZER`.
- No local selftests in this file.
