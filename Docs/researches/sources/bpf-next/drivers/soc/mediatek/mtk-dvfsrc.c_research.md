# Research: sources/bpf-next/drivers/soc/mediatek/mtk-dvfsrc.c

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mtk-dvfsrc.c`
Purpose: SoC-specific DVFS Resource Controller driver exposing bandwidth/OPP/vcore request APIs and boot-time initialization.

Important symbols/config:
- `struct dvfsrc_soc_data` is the central per-SoC ops table: register layout, OPP discovery, BW conversion, set/query/wait hooks, and bandwidth constraints.
- Supports multiple protocol generations: v1/v2/v4 level encodings, bandwidth units, and gear-table discovery.
- Public APIs: `mtk_dvfsrc_send_request()` and `mtk_dvfsrc_query_info()`.
- Probe path uses `arm_smccc_smc(MTK_SIP_DVFSRC_VCOREFS_CONTROL, INIT/START, ...)`, so firmware cooperation is mandatory.

Dependencies/integration:
- Platform driver with MMIO, clock, child population, ARM SMCCC, and public `linux/soc/mediatek/dvfsrc.h`.
- Child devices are populated from DT after OPP table setup, suggesting this node is also a container for related subdevices.

Risks/study notes:
- `dvfsrc_set_opp_level_v1()` writes the v1-style packed request to `DVFSRC_SW_REQ`, even though the field definitions used are `DVFSRC_V1_SW_REQ2_*`; worth checking against register layout expectations.
- `dvfsrc_get_hw_opps_v4()` allocates `num_opps + 1` entries and iterates `<= num_opps`; that matches its “+1 because zero is a valid level” convention, but the indexing is easy to misread.
- Wait logic varies by generation: some requests wait on target gears, others on decoded OPP tables, so debugging needs SoC-specific expectations.
