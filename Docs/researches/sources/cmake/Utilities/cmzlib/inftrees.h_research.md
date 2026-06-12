# Research: sources/cmake/Utilities/cmzlib/inftrees.h

## Purpose
`inftrees.h` defines the decoder-table representation and the table-size contracts used by the inflater’s Huffman table builder and consumers.

## Important APIs/data structures
- `code` struct:
  - `op` encodes literal/table-link/length-distance/end/invalid semantics.
  - `bits` is the number of bits consumed for this entry.
  - `val` is the literal value, base length/distance, or subtable offset.
- `ENOUGH_LENS`, `ENOUGH_DISTS`, and `ENOUGH` define maximum storage required for dynamic literal/length and distance tables with the current root-table widths.
- `codetype` enum selects table-construction mode: `CODES`, `LENS`, `DISTS`.
- Declares `inflate_table()`.

## Control flow
- The header itself has no executable flow, but its `op` encoding defines how `inflate.c` and `inffast.c` interpret table entries:
  - literal,
  - subtable link,
  - length/distance with extra bits,
  - end-of-block,
  - invalid code.

## Dependencies
- Used by `inftrees.c`, `inflate.c`, `inffast.c`, and indirectly by `inffixed.h`.
- Relies on zlib visibility and pointer macros through transitive includes in consumers.

## Integration points
- `inflate_table()` produces arrays of `code`.
- `inflate.c` stores those arrays in `inflate_state.codes`.
- `inffast.c` uses the same encoding for its hot decode loop.
- `inffixed.h` hardcodes data in this representation.

## Risks
- The `ENOUGH_*` constants are not arbitrary; they are derived from specific root-table width choices in `inflate.c`. Any change in those widths requires recalculation here and in consuming storage.
- The compressed meaning packed into `op` is easy to misuse if a new consumer is added without following the documented encoding contract.
- Since `code` entries are only four bytes, attempts to extend semantics can have broad ripple effects.

## Test/build signals
- Decoder correctness across fixed and dynamic Huffman streams indirectly validates this header.
- Compile-time array sizing in `inflate_state.codes[ENOUGH]` depends on these constants, so build failures or sanitizer findings after table changes are strong signals of mismatch.
