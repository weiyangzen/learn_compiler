# Research: sources/bpf-next/arch/arm/mach-tegra/iomap.h

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/iomap.h`
- Purpose: central physical/virtual address map and translation macros for Tegra machine code.
- Important symbols: physical bases for IRAM, GIC, timers, clocks, PMC, EMC, CSITE; virtual windows `IO_*`; `IO_TO_VIRT()`/`IO_ADDRESS()` translate physical MMIO addresses into the static map.
- Dependencies/integration: consumed widely by C and assembly suspend/reset code.
- Risks/study notes: many low-level routines assume these constants exactly match hardware and static mappings; translation returns `NULL` outside predefined windows.
