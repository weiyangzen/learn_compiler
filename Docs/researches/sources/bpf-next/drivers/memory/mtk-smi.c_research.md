# Research: sources/bpf-next/drivers/memory/mtk-smi.c

Source group: `group-002274-c2a4194b8879`
Grouped report: `Docs/researches/groups/group-002274-c2a4194b8879_research.md`

## `sources/bpf-next/drivers/memory/mtk-smi.c`
- Purpose: large MediaTek SMI interconnect driver covering both common/sub-common blocks and local arbiters (larbs); configures MMU routing, per-port OSTD throttles, clocks, and runtime PM behavior.
- Important symbols/config: `struct mtk_smi`, `struct mtk_smi_larb`, `struct mtk_smi_common_plat`, `struct mtk_smi_larb_gen`; key flows are `mtk_smi_larb_config_port_gen2_general()`, `mtk_smi_common_resume()`, component bind/unbind, and many SoC-specific `ostd`/`bus_sel` tables.
- Dependencies/integration: platform drivers for `mtk-smi-common` and `mtk-smi-larb`; integrates with IOMMU/component framework, runtime PM, bulk clocks, device links, and optionally secure monitor calls (`arm_smccc_smc`) for secure-world MMU control.
- Risks/study notes: heavy SoC table content means correctness is data-driven and hard to audit locally; some larbs bypass common config entirely via `larb_direct_to_common_mask`; secure port setup can fail at runtime if firmware support is missing; the file is an interconnect glue layer more than a pure memory controller.
