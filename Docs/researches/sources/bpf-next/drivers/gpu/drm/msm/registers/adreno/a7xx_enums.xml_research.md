# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a7xx_enums.xml

Source group: `group-001725-2b8a779ddd48`
Grouped report: `Docs/researches/groups/group-001725-2b8a779ddd48_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a7xx_enums.xml`
- Purpose: A7xx enum definitions for state RAM/statetype IDs, debug bus routing, cluster identifiers, and state-location identifiers.
- Important symbols/configuration: `a7xx_statetype_id` is the dominant table and names many TP/SP/HLSQ RAM/tag/state spaces; `a7xx_state_location` partitions state address spaces; `a7xx_cluster` labels scheduling/placement clusters; `a7xx_debugbus_id` is a large routing map covering BR/BV split blocks, multi-instance RB/CCU/VFD/TP/USP/USPTP, and DP/DSTR-specific debug taps.
- Dependencies: imports common Adreno XML only.
- Integration role: provides symbolic IDs for A7xx state loading/debug infrastructure, reflecting architectural growth versus A6xx, especially more explicit front/back-end partitioning and per-instance debug visibility.
- Risks: numeric spaces are sparse and non-uniform; many identifiers look like firmware or state-loader contract values rather than simple register enums, so reordering or “compacting” would be unsafe. The meaning of some suffixes (`BR`, `BV`, `DSTR`) must come from consumers or other files, not this file alone.
- Study notes: compare `a7xx_statetype_id` to A6xx `a6xx_shader_id` and A8xx `a8xx_statetype_id` to see the progression from older shader-state naming toward richer slice/subsystem state spaces.
