# Research: sources/bpf-next/arch/arm/mach-sa1100/include/mach/reset.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/reset.h`
Small reset-status API over `RCSR`, defining generic reset cause bits and `clear_reset_status()`. It depends on `hardware.h`; study note is that the abstract status names only partially map onto raw SA1100 `RCSR_*` naming and may hide platform-specific interpretation.
