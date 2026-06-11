# Research: sources/bpf-next/arch/arm/mach-sunxi/platsmp.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-sunxi/platsmp.c`
- Purpose: simpler SMP bring-up for sun6i A31 and sun8i A23-class single-cluster systems.
- Important symbols: `sun6i_smp_prepare_cpus()`/`sun8i_smp_prepare_cpus()` map PRCM and CPUCFG blocks; boot paths write `secondary_startup` into `CPUCFG_PRIVATE0_REG`, manipulate reset/L1/debug bits, and power ungate CPUs.
- Dependencies/integration: published through `CPU_METHOD_OF_DECLARE` for `"allwinner,sun6i-a31"` and `"allwinner,sun8i-a23"` enable methods.
- Risks/study notes: no teardown/unmap path; if DT compatible names or register layouts diverge, boot of secondary cores fails with only basic error handling.
