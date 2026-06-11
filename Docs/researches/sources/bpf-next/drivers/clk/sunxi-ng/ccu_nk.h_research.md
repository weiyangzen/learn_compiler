# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_nk.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_nk.h`
Purpose: descriptor/macros for N-K clocks. Important symbols/config: `struct ccu_nk` and `SUNXI_CCU_NK_WITH_GATE_LOCK_POSTDIV`. Dependencies/integration: SoC tables use this mostly for PLLs with one multiplier and one auxiliary factor. Risks/study notes: `struct ccu_nk` contains both a top-level `reg` field and `common.reg`; actual ops use `common`, so extensions should follow the macro patterns rather than populate fields manually.
