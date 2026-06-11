# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_0_offset.h

Source group: `group-001484-36eef45ccb72`
Grouped report: `Docs/researches/groups/group-001484-36eef45ccb72_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_0_offset.h`
- Purpose: register-offset table for the AMD HDP 4.0 `hdp_hdpdec` block at base `0x3c80`; it is pure MMIO metadata, not executable logic.
- Important symbols: `mmHDP_*` macros map register names to word offsets and `*_BASE_IDX` is uniformly `0`. Coverage includes MMHUB tuning (`mmHDP_MMHUB_TLVL`, `mmHDP_MMHUB_CNTL`), host/cache control (`mmHDP_HOST_PATH_CNTL`, `mmHDP_MISC_CNTL`, `mmHDP_READ_CACHE_INVALIDATE`), MEMIO sideband access, XDP direct-to-HDP messaging, P2P BAR programming, and error/violation status (`mmHDP_XDP_GPU_IOV_VIOLATION_LOG`, `mmHDP_XDP_MMHUB_ERROR`).
- Dependencies: meant to be paired with the matching `hdp_4_0_sh_mask.h` bitfield definitions and whatever driver code performs register read/modify/write.
- Integration role: this is the address layer for ASIC-specific HDP programming; other code can stay symbolic and avoid hardcoding offsets.
- Risks: many `RSVD_*` registers are exposed and should not be touched casually; mixing this header with another generation’s mask header would silently target wrong fields; all offsets are version-fixed, so reuse across ASIC families is unsafe.
- Study notes: notable absence of per-surface flag registers found in newer generations; `HDP_MEM_POWER_LS` and single `GPU_IOV_VIOLATION_LOG` indicate an older control layout.
