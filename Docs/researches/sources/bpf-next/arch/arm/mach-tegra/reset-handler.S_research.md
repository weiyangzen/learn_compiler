# Research: sources/bpf-next/arch/arm/mach-tegra/reset-handler.S

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/reset-handler.S`
- Purpose: CPU reset dispatcher and resume trampoline copied into IRAM, handling secondary boot, LP1/LP2 resume, unexpected resets, and some CPU errata setup.
- Important symbols: `tegra_resume`, `tegra_resume_trusted_foundations`, `__tegra_cpu_reset_handler`, `__tegra_cpu_reset_handler_data`, and `__tegra_cpu_reset_handler_end`; data slots are indexed via `RESET_DATA(...)`.
- Dependencies/integration: tightly coupled to `reset.c`, `reset.h`, `sleep.S`, and SoC register constants in `iomap.h`; branches to `secondary_startup`, `cpu_resume`, or IRAM LP1 handler based on state bits.
- Risks/study notes: position-independent IRAM code with SoC- and CPU-specific branches is fragile; unexpected reset paths can power-gate or clock-kill CPUs and then spin forever.
