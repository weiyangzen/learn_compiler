# Research: sources/bpf-next/arch/arm/mach-socfpga/pm.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-socfpga/pm.c`
Suspend-to-RAM support that allocates executable OCRAM from `mmio-sram`, copies the `socfpga_sdram_self_refresh` routine there using `fncpy`, and runs it inside `cpu_suspend()`. Dependencies include genalloc, `__arm_ioremap_exec`, and global `sdr_ctl_base_addr`; risk is that suspend capability entirely depends on OCRAM reservation and successful code relocation.
