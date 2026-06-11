# Research: sources/binutils-gdb/sim/common/sim-endian.h

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-endian.h`
- Purpose: public endian-conversion API plus macros for in-place conversion and host subword addressing/value extraction.
- Important symbols: `H2T_*`, `T2H_*`, `H2BE_*`, `H2LE_*`, `SWAP_*`, generic in-place macros `H2T`, `T2H`, `SWAP`, offset helpers `AH*`/`AL*`/`A*`, and value composition helpers like `U8_1`, `U16_8`.
- Dependencies/integration: built on `sim-types.h` and compile-time target word-size macros; optionally includes `sim-endian.c`.
- Risks: in-place macros skip 16-byte cases in several switch statements, so generic macro conversion is incomplete for `unsigned_16`; heavy macro use makes type mistakes easy.
- Study notes: this layer is more than endian swapping; it also standardizes how host words are decomposed/reassembled for simulator register/memory logic.
