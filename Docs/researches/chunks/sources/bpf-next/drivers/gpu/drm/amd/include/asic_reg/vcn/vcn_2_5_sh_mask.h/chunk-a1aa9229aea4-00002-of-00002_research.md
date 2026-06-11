## sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_sh_mask.h

This chunk is the back half of a register bitfield header for AMD VCN/UVD hardware. It defines `__SHIFT` and `__MASK` macros only; there is no executable logic. Its purpose is to let low-level DRM/AMDGPU code pack and unpack MMIO register fields for video decode, command submission, memory interface, DMA/encode blocks, and later RAS/JPEG status additions.

Important symbols and configuration are grouped by hardware `addressBlock` comments:
- `uvd0_ecpudec`: VCPU cache windowing and control such as `UVD_VCPU_CACHE_OFFSET*`, `UVD_VCPU_CACHE_SIZE*`, `UVD_VCPU_NONCACHE_*`, `UVD_VCPU_CNTL`, `UVD_VCPU_TRCE*`. These describe firmware-visible cache/non-cache apertures, reset/clock/debug control, and trace readback.
- `uvd0_uvd_mpcdec`: motion-prediction/cache controls like `UVD_MP_SWAP_CNTL`, `UVD_MPC_CNTL`, `UVD_MPC_SET_MUX*`, `UVD_MPC_SET_ALU`, `UVD_MPC_PERF*`. These are mostly layout, swap, mux, and perf-counter fields.
- `uvd0_uvd_rbcdec`: ring-buffer controller definitions such as `UVD_RBC_RB_CNTL`, `UVD_RBC_RB_RPTR/WPTR`, `UVD_RBC_IB_SIZE`, `UVD_SEMA_*`, `UVD_ENGINE_CNTL`, `UVD_JOB_START`. This is the command submission/control path for UVD jobs.
- `uvd0_uvdgendec`: `UVD_LCM_CGC_CNTRL` for clock-gating timing.
- `uvd0_lmi_adpdec`: a large set of LMI memory-interface registers, including 64-bit BAR splits (`*_64BIT_BAR_LOW/HIGH`), VMID assignment (`*_VMID*`), coherency/urgent/latency/perf controls (`UVD_LMI_CTRL`, `UVD_LMI_CTRL2`, `UVD_LMI_URGENT_CTRL`, `UVD_LMI_LAT_*`, `UVD_LMI_PERFMON_*`), and buffer VMIDs for RBC/IB.
- `uvd0_uvdnpdec`: `MDM_DMA_*`, `MDM_ENC_PIPE_BUSY`, `MDM_WIG_PIPE_BUSY` for DMA and encode-pipeline busy-state reporting.
- `lmi_adp_indirect`: indirect CRC readback registers `UVD_LMI_CRC0..3`.
- End-of-file additions are explicitly labeled for VCN/JPEG `2_6_0`, e.g. `VCN_RAS_CNTL`, `UVD_RAS_*_STATUS`, and extra interrupt enable bits.

Dependencies and integration role:
- This header is effectively an ABI contract between driver code and the ASIC register layout.
- It is meant to be consumed alongside matching register offset headers and MMIO access helpers elsewhere in the AMDGPU stack.
- The driver will combine these macros into read/modify/write sequences; this file alone does not define addresses, only field encodings.

Risks visible in this chunk:
- The file is named for `vcn_2_5`, but the tail includes explicit `2_6_0` RAS/JPEG symbols; generation mismatches are an obvious maintenance hazard.
- Macros are untyped and manually composed, so callers must shift/mask correctly and avoid reserved bits like `RFU`.
- Many fields are hardware-facing control bits (`SOFT_RESET`, `CLK_EN`, coherency enables, urgent/stall controls); incorrect programming can hang or desynchronize the block.
- Several registers use repeated split-low/high BAR patterns and per-client VMIDs, which are easy to mis-pair.

Study notes:
- Read this only with the matching register-offset header; `addressBlock` names are the best guide to functional grouping.
- The most integration-critical areas in this chunk are RBC command submission, LMI BAR/VMID/coherency setup, and VCPU control/reset.
- The RAS/JPEG additions at the end should be treated as cross-generation extensions rather than core VCN 2.5 material.
