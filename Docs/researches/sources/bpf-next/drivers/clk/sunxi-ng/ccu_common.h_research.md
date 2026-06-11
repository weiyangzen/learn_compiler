# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_common.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_common.h`
Purpose: central type/feature definition header for the sunxi-ng CCU framework. Important symbols/config: `CCU_FEATURE_*` flags, `CCU_MMC_NEW_TIMING_MODE`, `CCU_SUNXI_UPDATE_BIT`, `struct ccu_common`, `struct sunxi_ccu_desc`, and notifier payloads `ccu_pll_nb`. Dependencies/integration: included by nearly every implementation header/source; feature bits control behavior in generic ops code rather than per-SoC branches. Risks/study notes: much of the framework’s behavior is implicit through `features`, so studying any clock type requires checking both the struct fields and the active feature flags.
