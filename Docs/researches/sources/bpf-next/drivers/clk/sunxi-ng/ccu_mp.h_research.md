# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_mp.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_mp.h`
Purpose: descriptor/macros for M-P clocks, including dual-divider, fixed-postdiv, and MMC-specialized constructors. Important symbols/config: `struct ccu_mp`, macros like `SUNXI_CCU_MP_WITH_MUX_GATE`, `*_POSTDIV`, `*_DUALDIV`, and `SUNXI_CCU_MP_MMC_WITH_MUX_GATE`. Dependencies/integration: static SoC clock definitions use these macros to choose the right ops/features automatically. Risks/study notes: `P` can mean power-of-two shift or arithmetic divider depending on `CCU_FEATURE_DUAL_DIV`, so the constructor choice materially changes rate math.
