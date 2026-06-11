# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_pcs.h

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_pcs.h`
- Purpose: public PCS definitions used by the integrated PCS implementation and its callers.
- Important symbols: `struct stmmac_pcs_info` carries register offsets and masks; `struct stmmac_pcs` embeds `struct phylink_pcs` plus MMIO pointers and capability state.
- Register/configuration content: defines AN control register bits such as `GMAC_AN_CTRL_ANE`, `GMAC_AN_CTRL_RAN`, and `GMAC_AN_CTRL_SGMRAL`.
- Dependencies: phylink, slab/io helpers, and `common.h`; forward-declares `struct stmmac_priv`.
- Integration role: `phylink_pcs_to_stmmac_pcs()` is the core container conversion used throughout `stmmac_pcs.c`. Exported init/IRQ/interface-select prototypes connect PCS code into the main driver.
- Study note: `dwmac_ctrl_ane()` is inline and directly mutates MMIO state, so AN enable/restart semantics are centralized here rather than in the `.c` file.
