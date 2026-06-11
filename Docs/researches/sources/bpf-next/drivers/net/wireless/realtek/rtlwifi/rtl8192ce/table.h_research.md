# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/table.h

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/table.h`
- Purpose: declarations and compile-time lengths for the initialization tables in `table.c`.
- Important symbols: `*_LENGTH` macros and `extern u32 ...[]` declarations for PHY, PG, radio, MAC, and AGC arrays.
- Dependencies: `linux/types.h` for `u32`.
- Integration role: lets `phy.c` select the correct data set at runtime based on RF topology/chip version.
- Risks: table lengths are part of the parser contract in `phy.c`; mismatches would cause silent truncation or overrun.
- Study notes: lengths reveal expected tuple formats indirectly: e.g. PHY/MAC/AGC arrays use even counts, PG array uses triples.
