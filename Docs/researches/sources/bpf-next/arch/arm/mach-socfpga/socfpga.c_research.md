# Research: sources/bpf-next/arch/arm/mach-socfpga/socfpga.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-socfpga/socfpga.c`
Core machine file for SoCFPGA and Arria10: maps system/reset/SDR manager bases from DT, initializes irqchip plus optional ECC and reset controller support, and implements warm/cold restart through reset manager control registers. `socfpga_sysmgr_init()` is the key initializer; risk is weak validation around DT node lookup and the unchecked cast/write of `cpu1-start-addr`.
