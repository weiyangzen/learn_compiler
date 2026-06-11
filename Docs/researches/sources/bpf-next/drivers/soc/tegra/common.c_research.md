# Research: sources/bpf-next/drivers/soc/tegra/common.c

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/tegra/common.c`
- Purpose/integration: Shared Tegra SoC helpers; `soc_is_tegra()` identifies classic DT compatibles, and `devm_tegra_core_dev_init_opp_table()` configures device OPP support, including Tegra-specific supported-hw filtering and optional initial OPP state synchronization.
- Key details/risks: Dependencies are clock, runtime PM, OPP core, and `tegra_sku_info` from fuse code; `tegra_core_dev_init_opp_state()` temporarily enables runtime PM so GENPD performance votes cache correctly, then does a dummy `dev_pm_opp_set_rate()`. Study note: only Tegra20/30/114 currently populate `supported_hw`; later SoCs return early, and the nearby comment about “pre-Tegra124” vs “Tegra124+” support is worth re-reading because the wording appears inconsistent with the code path.
