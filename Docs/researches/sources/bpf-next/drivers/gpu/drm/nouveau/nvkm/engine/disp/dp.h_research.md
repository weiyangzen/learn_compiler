# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/dp.h

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/dp.h`
Purpose: DP API declarations plus a local DPCD register/bit definition set used by training code. Important symbols/configuration: `nvkm_dp_new()`, `nvkm_dp_enable/disable()`, and constants like `DPCD_RC*`, `DPCD_LC*`, `DPCD_LS*`, `DPCD_LTTPR_*`. Dependencies/integration: shared by `dp.c` and per-generation SOR DP implementations. Risks/study notes: constants are part of the effective HW/protocol ABI; mismatches here would silently corrupt training behavior.
