# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_platform.h

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_platform.h`
- Purpose: declarations for platform/DT helpers and PM ops used by wrapper drivers and the core.
- Important symbols: `devm_stmmac_probe_config_dt()`, `stmmac_get_platform_resources()`, `stmmac_pltfr_probe()/remove()`, `stmmac_pltfr_pm_ops`, and `stmmac_pltfr_find_clk()`.
- Dependencies: `stmmac.h` for shared structures.
- Integration role: the inline `get_stmmac_bsp_priv()` gives wrapper/platform code access to `plat->bsp_priv` by walking `device -> net_device -> stmmac_priv`.
- Study note: this header is a thin facade; most semantics live in `stmmac_platform.c`.
