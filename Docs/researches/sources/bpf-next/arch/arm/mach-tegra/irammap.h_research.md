# Research: sources/bpf-next/arch/arm/mach-tegra/irammap.h

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/irammap.h`
- Purpose: IRAM layout definitions used by reset and suspend code.
- Important symbols: `TEGRA_IRAM_RESET_HANDLER_OFFSET/SIZE` reserve the first 1 KiB for CPU reset handling; `TEGRA_IRAM_LPx_RESUME_AREA` marks the LPx resume buffer.
- Dependencies/integration: used by reset-handler copying and LP1 resume code.
- Risks/study notes: overlap mistakes here would corrupt reset or resume trampolines.
