## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_1_0_sh_mask.h`

Purpose: generated-style register bitfield header for AMD VCN 1.0/UVD blocks. It defines `__SHIFT` and `__MASK` macros for programming and decoding MMIO registers across power-gating, clock-gating, JPEG, JRBC/RBC rings, LMI address windows, semaphores, VCPU cache windows, and soft-reset/status paths.

Important symbols/configuration:
- Power/PG: `UVD_PGFSM_CONFIG`, `UVD_PGFSM_STATUS`, `UVD_POWER_STATUS`, `CC_UVD_HARVESTING`, `UVD_DPG_*`.
- JPEG decode/control: `UVD_JPEG_CNTL`, `UVD_JPEG_RB_*`, `UVD_JPEG_ADDR_CONFIG`, `UVD_JPEG_GPCOM_*`, `JPEG_CGC_*`.
- Command/ring engines: `UVD_JRBC_*`, `UVD_RBC_*`, `UVD_RB_*` including multiple ring instances (`2/3/4` suffixes).
- Memory/interface: `UVD_LMI_*`, `*_64BIT_BAR_*`, `*_VMID`, `*_SWAP_CNTL`, `UVD_LMI_STATUS`.
- Clocks/resets: `UVD_CGC_*`, `UVD_SUVD_CGC_*`, `UVD_SOFT_RESET`, `UVD_JRBC_SOFT_RESET`.
- Firmware/scratch/context: `UVD_GP_SCRATCH*`, `UVD_SCRATCH*`, `UVD_CTX_*`, `UVD_CONTEXT_ID*`, `UVD_GPCOM_SYS_*`, `UVD_GPCOM_VCPU_*`.

Dependencies:
- Pure preprocessor header; intended to pair with register-offset headers and MMIO access helpers elsewhere.
- Naming implies consumption by AMDGPU/DRM driver code that composes register values via shifts/masks and reads back status fields.

Integration role:
- This is the ABI description layer between driver code and VCN 1.0 hardware registers.
- Block comments (`addressBlock: ...`) partition fields by hardware sub-block, which helps map driver init/power/ring code to the right register families.
- Repeated address/config families for decode, encode, JPEG, SUVD, and memory windows indicate one shared bitfield vocabulary across multiple engine paths.

Risks:
- Hardware-facing constants are brittle: a wrong mask/shift causes silent misprogramming.
- Similar register families with near-identical names (`RBC` vs `JRBC`, `JPEG` vs `ENC`, `CACHE` vs `NC`) make copy/paste mistakes likely.
- Bit widths are encoded only implicitly in masks; callers must correctly shift/mask and preserve unrelated bits.
- Mixed domains in one file increase the chance of using a VCN 1.0 field definition against a different IP version.

Study notes:
- Read this together with the matching offset header; this file alone says how bits are packed, not where registers live.
- The easiest navigation path is by subsystem: power gating, JPEG, ring buffers, LMI/VMID, clock gating, reset/status.
- The presence of multiple ring base/wptr/rptr groups suggests multiple queues/contexts are hardware-supported and driver code likely selects among them by suffix.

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
