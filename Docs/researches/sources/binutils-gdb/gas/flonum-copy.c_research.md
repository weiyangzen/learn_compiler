# Research: sources/binutils-gdb/gas/flonum-copy.c

Source group: `group-000209-4a0ea0469bdb`
Grouped report: `Docs/researches/groups/group-000209-4a0ea0469bdb_research.md`

## `sources/binutils-gdb/gas/flonum-copy.c`
- Purpose: copies one `FLONUM_TYPE` into another, truncating or zero-extending to fit the destination storage window.
- Important symbols/configuration: `flonum_copy` preserves sign, handles the zero-value convention (`leader < low`), and either copies fully or drops low-order littlenums while adjusting exponent.
- Dependencies: includes `as.h`, so it depends on GAS’s `FLONUM_TYPE` and `LITTLENUM_TYPE` definitions plus contiguous littlenum storage.
- Integration role: utility routine for floating-point normalization/conversion paths that need to move flonums between differently sized buffers.
- Risks: truncation is lossy and there is no rounding policy beyond raw chopping. The code assumes no gaps in packed littlenum arrays.
- Study notes: the key invariant is that exponent compensates when low-order words are discarded from the copied representation.
