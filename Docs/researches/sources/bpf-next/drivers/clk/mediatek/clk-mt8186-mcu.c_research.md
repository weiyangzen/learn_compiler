# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8186-mcu.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8186-mcu.c`
Purpose: exposes MT8186 MCU PLL source muxes used by CPU frequency management. Important symbols/config: `mcu_muxes[]` defines only three composite muxes at `CPU_PLLDIV_CFG0/1` and `BUS_PLLDIV_CFG`, selecting among `clk26m`, dedicated ARM/CCI PLLs, `mainpll`, and `univpll_d2`; comments note dividers are bootloader-initialized and Linux only changes muxes. Dependencies/integration: bound to `mediatek,mt8186-mcusys`; used by cpufreq/DVFS logic rather than by peripheral drivers. Risks/study notes: intentionally narrow scope means changing divider behavior here would conflict with the stated bootloader contract.
