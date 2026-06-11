# Research: sources/bpf-next/arch/arm/mach-rockchip/sleep.S

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rockchip/sleep.S`
Resume blob copied into SRAM for RK3288 suspend/resume: disables interrupts, keeps only CPU0 running, optionally restores `L2CTLR`, loads saved SP and branches to the physical resume entry, while exporting bootdata words and `rk3288_bootram_sz`. This is binary-critical assembly with strict layout assumptions because `pm.c` copies exactly `rk3288_bootram_sz` bytes.
