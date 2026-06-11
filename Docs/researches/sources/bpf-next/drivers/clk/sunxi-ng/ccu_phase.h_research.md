# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_phase.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_phase.h`
Purpose: descriptor header for phase clocks. Important symbols/config: `struct ccu_phase` with `shift`/`width` and the `SUNXI_CCU_PHASE` declaration macro. Dependencies/integration: used in MMC-related SoC clock tables. Risks/study notes: the type is intentionally minimal because all interesting behavior comes from runtime parent-rate inspection in `ccu_phase.c`.
