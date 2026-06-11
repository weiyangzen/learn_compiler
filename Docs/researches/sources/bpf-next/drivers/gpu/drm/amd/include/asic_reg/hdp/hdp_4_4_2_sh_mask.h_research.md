# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_4_2_sh_mask.h

Source group: `group-001484-36eef45ccb72`
Grouped report: `Docs/researches/groups/group-001484-36eef45ccb72_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_4_2_sh_mask.h`
- Purpose: HDP 4.4.2 bitfield definitions for the offsets above.
- Important symbols: new per-surface flags (`HDP_SURFACE_*`), richer `HDP_MISC_CNTL` with atomic-buffer/FED/ECC/early-wrack controls, more detailed `HDP_MEM_POWER_CTRL`, override bits in `HDP_MMHUB_CNTL` and `HDP_XDP_HDP_MC_CFG`, split violation logging via `HDP_XDP_GPU_IOV_VIOLATION_LOG2`, and `HDP_XDP_MMHUB_ERROR` with `*_FED` bits.
- Dependencies: intended to be paired with `hdp_4_4_2_offset.h`; uses the same preprocessor-only convention as other AMD ASIC register headers.
- Integration role: exposes generation-specific policy knobs for cache behavior, memory power gating, virtualization violation reporting, and P2P/XDP routing.
- Risks: several fields changed width/meaning from 4.0. Example: `HDP_MMHUB_TLVL` masks become 4-bit wide, `HDP_XDP_BUSY_STS` expands to `0x00FFFFFF`, `HDP_EDC_CNT` shrinks to one `MEM0_SED_COUNT`, and `GPU_IOV_VIOLATION_LOG` loses `INITIATOR_ID` because it moved into `LOG2`.
- Study notes: this is the clearest sign of a layout evolution rather than a cosmetic rename; code that assumes old monolithic status registers or old cache-control bits would need per-generation handling.
