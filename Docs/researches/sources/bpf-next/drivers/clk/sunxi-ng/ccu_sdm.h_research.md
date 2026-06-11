# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_sdm.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_sdm.h`
Purpose: SDM data structure/prototype header. Important symbols/config: `struct ccu_sdm_setting` stores exact rate/pattern/factors, `struct ccu_sdm_internal` stores tuning register metadata, and `_SUNXI_CCU_SDM()` wraps table setup. Dependencies/integration: embedded in `struct ccu_nm` for SDM-capable PLLs. Risks/study notes: the pattern field is opaque vendor-derived state, so extending tables requires external hardware knowledge or known-good values.
