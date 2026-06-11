# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw-common.c

Source group: `group-002665-50a5d90eb45c`
Grouped report: `Docs/researches/groups/group-002665-50a5d90eb45c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw-common.c`
- Purpose: small shared helper for extracting TI Ethernet MAC addresses from SoC control-module/syscon registers across several older TI platforms.
- Important symbols/config:
  `ti_cm_get_macid()` dispatches by machine/device compatibility to SoC-specific register layouts implemented in `davinci_emac_3517_get_macid()` and `cpsw_am33xx_cm_get_macid()`.
  Uses syscon phandles and register offsets such as `0x630`, `0x110`, `0x30`, `0x514`.
- Dependencies/integration:
  Depends on DT compatibility strings and syscon/regmap. Exported as `EXPORT_SYMBOL_GPL` for reuse by other TI Ethernet drivers.
- Risks:
  Entirely DT/compatibility driven; wrong machine match or syscon layout means silent wrong MAC retrieval.
  If the syscon phandle is missing, some paths intentionally return `0`, so callers must still validate the resulting address.
- Study notes:
  This file is a pure utility and not directly tied to AM65 NUSS logic in the visible subset.
