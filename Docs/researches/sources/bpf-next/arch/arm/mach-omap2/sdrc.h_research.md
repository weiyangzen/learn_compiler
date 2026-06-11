# Research: sources/bpf-next/arch/arm/mach-omap2/sdrc.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/sdrc.h`
- Purpose: SDRC/SMS register helpers, timing-data structures, and register/bit definitions for OMAP2/3 memory controller support.
- Important symbols: inline `sdrc_{read,write}_reg()` and `sms_{read,write}_reg()`, `struct omap_sdrc_params`, `struct memory_timings`, `SDRC_*` register offsets, and refresh-control presets like `SDRC_RFR_CTRL_165MHz`.
- Dependencies/integration: shared by SDRC C and assembly paths; depends on globals set by `omap2_set_globals_sdrc()`.
- Risks/study notes: refresh/timing presets are documented as representative rather than universal; callers changing clock rates must understand the DLL/reprogramming path.
