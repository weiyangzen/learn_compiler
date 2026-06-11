# Research: sources/binutils-gdb/sim/common/sim-n-endian.h

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-n-endian.h`
- Purpose: template generating width-specific endian conversion and word-slicing helpers.
- Important symbols: `endian_t2h_N`, `endian_h2t_N`, `swap_N`, `endian_h2be_N`, `endian_be2h_N`, `endian_h2le_N`, `endian_le2h_N`, `offset_N`.
- Dependencies: requires `N`; uses `HOST_BYTE_ORDER`, `CURRENT_TARGET_BYTE_ORDER`, `_SWAP_N`, and `INLINE_SIM_ENDIAN`.
- Integration role: low-level conversion layer reused by core-memory and possibly register/packing code to keep target-vs-host representation consistent.
- Risks: `offset_N` assumes structured multiword storage layout and asserts exact divisibility; template errors would replicate across all generated widths.
- Study notes: pair with `sim-n-core.h` to see where these helpers are consumed in hot paths.
