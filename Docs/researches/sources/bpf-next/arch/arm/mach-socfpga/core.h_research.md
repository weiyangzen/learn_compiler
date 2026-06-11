# Research: sources/bpf-next/arch/arm/mach-socfpga/core.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-socfpga/core.h`
Shared register offsets, reset bits, exported base pointers, OCRAM trampoline symbols, and suspend helper declarations for SoCFPGA. It is the central contract joining reboot, SMP, ECC, and suspend code; risk is that many globals (`sys_manager_base_addr`, `socfpga_cpu1start_addr`) must be initialized by `socfpga.c` before consumers run.
