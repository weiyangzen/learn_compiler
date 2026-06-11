# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_4_2_offset.h

Source group: `group-001484-36eef45ccb72`
Grouped report: `Docs/researches/groups/group-001484-36eef45ccb72_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_4_2_offset.h`
- Purpose: updated register-offset table for HDP 4.4.2 in address block `aid_hdp_hdpdec`, still based at `0x3c80`.
- Important symbols: prefixes switch to `regHDP_*` instead of `mmHDP_*`. New visible registers include per-surface flag tracking/clear (`regHDP_SURFACE_WRITE_FLAGS`, `regHDP_SURFACE_READ_FLAGS`, and clear variants), `regHDP_MEM_POWER_CTRL`, `regHDP_XDP_GPU_IOV_VIOLATION_LOG2`, and `regHDP_XDP_MMHUB_ERROR` moved to `0x014a`.
- Dependencies: version-matched partner is `hdp_4_4_2_sh_mask.h`; consumers must also tolerate the naming-style change from `mm` to `reg`.
- Integration role: same symbolic MMIO address catalog role as earlier headers, but for a revised HDP layout with expanded diagnostics and power-control granularity.
- Risks: offset reuse from 4.0 is unsafe because register set and positions changed; especially around power control, surface flag registers, and split IOV logging.
- Study notes: `regHDP_READ_CACHE_INVALIDATE` is absent here, while `DEBUG0` remains; the split `GPU_IOV_VIOLATION_LOG`/`LOG2` suggests diagnostic field expansion beyond a single 32-bit register.
