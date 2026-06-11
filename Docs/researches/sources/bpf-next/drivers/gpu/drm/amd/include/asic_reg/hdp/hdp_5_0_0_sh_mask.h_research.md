# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_5_0_0_sh_mask.h

Source group: `group-001484-36eef45ccb72`
Grouped report: `Docs/researches/groups/group-001484-36eef45ccb72_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_5_0_0_sh_mask.h`
- Purpose: bitfield definitions for HDP 5.0.0 register programming.
- Important symbols: `HDP_HOST_PATH_CNTL` adds `RD_CPL_BUF_EN`; `HDP_MISC_CNTL` includes old-style flush/cacheline controls plus newer `RAW_ADDR_CAM_ENABLE`, `MMHUB_EARLY_WRACK_ENABLE`, and `ATOMIC_FED_ENABLE`; `HDP_MEM_POWER_CTRL` matches newer split IPH/RC memory control; `HDP_EDC_CNT` expands to four SED counters; `GPU_IOV_VIOLATION_LOG` widens `VFID` to `0x01F00000`.
- Dependencies: must match `hdp_5_0_0_offset.h`; any field-programming helper logic must account for this generation’s exact masks.
- Integration role: encodes generation-specific behavior for cache invalidation, outstanding request limits, memory power gating, P2P mailbox setup, and MMHUB/XDP fault decoding.
- Risks: it is easy to misread this as identical to 4.0 because many names match, but masks do not. `HDP_MMHUB_TLVL` remains 3-bit here, unlike 4.4.2’s 4-bit fields; `VFID`, `EDC_CNT`, and host-path/cache bits also differ.
- Study notes: this file is a good example of why driver code usually needs per-ASIC register headers rather than a shared generic HDP definition.
