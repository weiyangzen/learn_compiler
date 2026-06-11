# Research: sources/bpf-next/drivers/net/phy/mscc/mscc_serdes.h

Source group: `group-002698-56595c8780e7`
Grouped report: `Docs/researches/groups/group-002698-56595c8780e7_research.md`

## `sources/bpf-next/drivers/net/phy/mscc/mscc_serdes.h`
- Purpose: minimal public header for the SerDes bring-up code. It exposes a handful of register offsets/bit positions used by `mscc_serdes.c` and declares `vsc85xx_sd6g_config_v2()`.
- Important symbols: `PHY_S6G_*` offsets for PLL, deserializer, input buffer, GP, and DFT config registers; `PHY_S6G_PLL5G_CFG2_GAIN_MASK` / `PHY_S6G_PLL5G_CFG2_ENA_GAIN` support the tune/detune helpers.
- Dependencies: intended to be included by the main mscc PHY driver and the SerDes implementation itself.
- Integration role: thin interface boundary between `mscc_main.c` and `mscc_serdes.c`.
- Risks: this header is intentionally incomplete; many related register constants live elsewhere (`mscc.h`), so understanding the full SerDes programming model requires cross-referencing multiple headers.
- Study notes: useful mainly as an index of which CSR blocks the SerDes code touches. The actual semantics are clearer in `mscc_serdes.c` than here.
