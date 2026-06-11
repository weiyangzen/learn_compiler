# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_hw_40xx_reg.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_40xx_reg.h`
- Purpose: register offsets and field masks for 40xx and some later-generation compatible IP blocks.
- Important symbols: host SS clock/reset/NOC/ICB/AON/power-island settings, verification address register, CPU SS NOC/IPC/doorbell/perf timer, and some 50xx-specific delay/fabric override registers.
- Dependencies/integration: consumed by IP power/boot/IRQ logic for 40xx/50xx/60xx paths.
- Risks/study notes: this header mixes 40xx and 50xx symbols; consumers must gate by generation explicitly.
