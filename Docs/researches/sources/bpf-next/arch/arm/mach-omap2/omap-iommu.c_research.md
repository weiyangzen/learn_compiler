# Research: sources/bpf-next/arch/arm/mach-omap2/omap-iommu.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap-iommu.c`
- Purpose: OMAP IOMMU integration quirks, mainly powerdomain retention constraints and DRA7 EMU clockdomain handling.
- Important symbols: `omap_iommu_set_pwrdm_constraint()`, `_get_pwrdm()`, `omap_iommu_dra7_emu_swsup_config()`, `struct pwrdm_link`.
- Dependencies: clock framework (`of_clk_get`, `to_clk_hw_omap`), clockdomain/powerdomain lookup, device tree compatibility.
- Integration role: lets IOMMU clients force their containing powerdomain ON around operations and keeps `emu_clkdm` awake for DRA7 DSP IOMMU instances.
- Risks: per-device cache is never freed; `_get_pwrdm()` depends on the parent clock provider and `clkdm_name` metadata being present.
- Study notes: only `ti,dra7-dsp-iommu` gets the EMU software-supervision quirk.
