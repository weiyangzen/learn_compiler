# Research: sources/binutils-gdb/sim/common/sim-bits.h

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-bits.h`
- Purpose: main bit-manipulation API for simulator decode/execute code, abstracting target bit numbering and target word size.
- Important symbols: `BIT*`, `MASK*`, `EXTRACTED*`, `INSERTED*`, `MOVED*`, `SEXT*`, rotations, alignment helpers, and generic aliases that flip between MSB- and LSB-based numbering via `WITH_TARGET_WORD_MSB`.
- Dependencies/integration: relies on `WITH_TARGET_WORD_MSB` and `WITH_TARGET_WORD_BITSIZE` from `sim-config.h`; optionally pulls in `sim-bits.c` for inline builds.
- Risks: macro layer is dense and shift-heavy, so misuse can produce subtle undefined behavior; `SHUFFLED(WORD,...)` expands through `_SHUFFLEDn(_word,...)`, which looks suspicious because `_word` is not a numeric width token.
- Study notes: a key convention is that generic target-width operations still use a 64-bit bit-numbering space, with 16/32-bit targets ignoring the non-native half.
