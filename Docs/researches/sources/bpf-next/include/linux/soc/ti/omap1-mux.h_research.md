# Research: sources/bpf-next/include/linux/soc/ti/omap1-mux.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/ti/omap1-mux.h`
- Purpose: legacy OMAP1 pin-mux enumeration and configuration entry points.
- Important symbols: `enum omap7xx_index`, `enum omap1xxx_index`, and `omap_cfg_reg(unsigned long reg_cfg)` with a stub when `CONFIG_OMAP_MUX` is absent.
- Dependencies/integration: platform code refers to symbolic mux entries rather than raw registers, matching the older non-pinctrl OMAP mux model.
- Risks/study notes: comments explicitly call this global header a historical artifact. The enum values are the ABI for board files using `omap_cfg_reg()`.
