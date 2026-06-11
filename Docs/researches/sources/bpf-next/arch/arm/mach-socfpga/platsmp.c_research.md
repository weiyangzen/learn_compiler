# Research: sources/bpf-next/arch/arm/mach-socfpga/platsmp.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-socfpga/platsmp.c`
SoCFPGA SMP bring-up using a trampoline copied to physical 0, CPU1 reset toggling through reset manager registers, and SCU enablement from DT. Key split is legacy vs Arria10 boot (`socfpga_boot_secondary()` vs `socfpga_a10_boot_secondary()`), and the hotplug implementation is intentionally minimal WFI-only with no true power-down.
