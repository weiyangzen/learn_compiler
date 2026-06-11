# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-anarion.c

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-anarion.c`
Purpose: very small glue layer for Adaptrum Anarion GMAC that programs a control block around the generic stmmac platform driver. Important symbols: `struct anarion_gmac`, `anarion_gmac_init/exit`, and `anarion_config_dt()` selecting only RGMII mode. Dependencies/integration: obtains standard stmmac platform resources and DT config, then injects BSP callbacks and private control-block state before `devm_stmmac_pltfr_probe()`. Risks/study notes: only RGMII is supported here; reset/config sequencing is intentionally minimal, so any board-specific quirks outside those two control registers would need other glue.
