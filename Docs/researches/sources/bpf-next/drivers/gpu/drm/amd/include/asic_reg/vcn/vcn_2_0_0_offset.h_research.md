# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_offset.h

Source group: `group-001561-553d4d91b7eb`
Grouped report: `Docs/researches/groups/group-001561-553d4d91b7eb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_offset.h`

Purpose: register offset map for AMD VCN 2.0.0. It assigns `mm...` register offsets and `..._BASE_IDX` values for JPEG decode/encode, JRBC, JMI/LMI, common JPEG clock-gating, power-gating, core UVD decode, NP/NP2 blocks, and MMSCH-related windows.

Important symbols/configuration:
- Layout is organized by `addressBlock` plus block `base address`, e.g. `uvd0_jpegnpdec`, `uvd0_uvddec`, `uvd0_uvdnpdec`, `uvd0_uvdnp2dec`.
- Register naming is MMIO-oriented: `mmUVD_*`, `mmJPEG_*`, `mmJRBBM_*`, `mmMDM_*`.
- Base indices are mostly `0` for JPEG-local blocks and `1` for broader UVD blocks, so callers likely use `(base, offset)` addressing rather than flat addresses.
- Core register groups mirror the VCN/UVD subsystems visible in the mask header:
  - JPEG decode/encode: `mmUVD_JPEG_*`, `mmUVD_JPEG_ENC_*`, `mmJPEG_*`.
  - Ring/control: `mmUVD_JRBC_*`, `mmUVD_JRBC_ENC_*`, `mmUVD_RBC_*`, `mmUVD_RB_*`.
  - Memory windows/VMIDs: `mmUVD_LMI_*`, `mmUVD_JMI_*`, many `*_64BIT_BAR_*`.
  - Power/clock/reset: `mmUVD_PGFSM_*`, `mmUVD_POWER_STATUS`, `mmUVD_CGC_*`, `mmJPEG_CGC_*`, `mmUVD_SOFT_RESET`, `mmUVD_MASTINT_EN`.

Dependencies:
- Designed to pair with version-matched shift/mask headers and register read/write infrastructure.
- Driver code depends on these offsets being exact for the VCN 2.0.0 IP block; offset names alone do not define field packing.

Integration role:
- This file is the address map layer for programming VCN 2.0.0 hardware.
- It bridges logical engine code to concrete per-block register locations, including specialized blocks for JPEG encode/decode, preemption fences, VMID routing, and MMSCH non-cache windows.
- The staged address blocks reflect the driver’s likely init order: power/JPEG common, then engine-specific rings, then LMI/JMI and scheduler windows.

Risks:
- Version skew is the main hazard: names overlap heavily with other VCN generations, but offsets can differ.
- Multiple near-duplicate engines (`JRBC`/`JRBC_ENC`, `JPEG`/`JPEG2`, `RB`/`OUT_RB`) raise the risk of targeting the wrong queue.
- `BASE_IDX` matters; callers that ignore index domains may hit the wrong register aperture.
- Large numbers of `64BIT_BAR_LOW/HIGH` pairs mean ordering and pairing bugs are easy when programming addresses.

Study notes:
- Use this as a map, not as semantics; field meaning must come from a matching mask header or hardware docs.
- The file shows architectural growth from VCN 1.x: more JPEG-specific blocks, explicit preemption fence registers, extra cache/non-cache windows, and MMSCH-related registers.
- For driver tracing, grouping by `addressBlock` is more useful than alphabetical lookup because it preserves hardware locality and subsystem boundaries.
