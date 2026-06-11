# Research: sources/bpf-next/drivers/thermal/samsung/exynos_tmu.c

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/samsung/exynos_tmu.c`
- Purpose/integration: Unified Exynos TMU driver spanning multiple SoCs, with SoC-specific register layouts, trim decoding, threshold programming, optional thermal emulation, shared IRQ handling, DT-based matching, and thermal zone registration.
- Key points/risks/study: `exynos_tmu_data` carries both hardware resources and a large function-pointer vtable selected in `exynos_map_dt_data()`; common helpers convert temp/code, sanitize efuse trim, gate clocks around MMIO, and update threshold bitfields. Risks: many SoC branches encode subtly different semantics; clock enable/disable uses plain `clk_enable/disable` after `clk_prepare`, and resume reinitializes hardware but does not visibly reapply dynamic trips beyond framework-driven updates.
