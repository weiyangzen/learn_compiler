# Research: sources/bpf-next/arch/arm/mach-socfpga/headsmp.S

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-socfpga/headsmp.S`
Secondary CPU trampoline copied to address 0 so CPU1 can fetch a boot function pointer from a system-manager-defined location. It depends on RAM starting at physical 0 and on `socfpga_cpu1start_addr`; the comment explicitly flags that this approach is not portable to other memory maps.
