# Research: sources/cmake/Utilities/cmzlib/inftrees.c

## Purpose
`inftrees.c` builds canonical Huffman decode tables for the inflater. It translates arrays of code lengths into the compact `code` lookup-table representation used by both the generic and fast inflate paths.

## Important APIs/data structures
- Single internal API: `inflate_table(codetype type, unsigned short FAR *lens, unsigned codes, code FAR * FAR *table, unsigned FAR *bits, unsigned short FAR *work)`.
- Private working arrays inside the function:
  - `count[]` for per-bit-length counts,
  - `offs[]` for symbol ordering offsets.
- Static base/extra lookup tables for literal/length and distance codes: `lbase`, `lext`, `dbase`, `dext`.
- Uses `code` and `codetype` from `inftrees.h`.

## Control flow
- Counts how many symbols use each code length.
- Finds minimum and maximum code lengths and normalizes the requested root table width.
- Rejects over-subscribed or incomplete code sets when invalid for the current table type.
- Sorts symbols by code length into the caller-provided `work[]` array.
- Iteratively assigns canonical Huffman codes, emitting `code` entries into the root table and any required subtables.
- Tracks used table slots and returns `1` if the caller-provided `ENOUGH_*` budget is insufficient.
- Fills any final incomplete slot with an invalid-code marker, advances `*table`, and returns the actual root width through `*bits`.

## Dependencies
- Includes `zutil.h` and `inftrees.h`.
- Consumed by `inflate.c` during dynamic-table construction and optionally during fixed-table generation when `BUILDFIXED` is enabled.

## Integration points
- `inflate.c` calls it three ways:
  - `CODES` for code-length alphabets,
  - `LENS` for literal/length alphabets,
  - `DISTS` for distance alphabets.
- The returned `code` tables are read directly by `inflate.c` and `inffast.c`, so the bit/operation encoding must remain synchronized with those consumers.

## Risks
- The function assumes all entries in `lens[]` are already within `0..MAXBITS`; that validation is the caller’s responsibility.
- Root table widths and `ENOUGH_*` constants are tightly linked. Changing one without recalculating the other can cause table overflow or false failure.
- Invalid or malicious compressed data tends to stress this function through edge-case code-length sets, so error handling must remain exact.

## Test/build signals
- Dynamic-Huffman compressed streams are the direct behavioral signal for this file.
- Corrupt-code-length tests should verify `invalid code lengths set`, `invalid literal/lengths set`, and `invalid distances set` paths in `inflate.c`.
- The comments reference exhaustive derivation of `ENOUGH_LENS` and `ENOUGH_DISTS`; those bounds are important build-time documentation when altering decode-table parameters.
