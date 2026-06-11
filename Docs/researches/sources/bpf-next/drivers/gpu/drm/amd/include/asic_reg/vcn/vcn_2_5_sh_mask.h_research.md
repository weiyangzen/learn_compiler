# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_sh_mask.h/chunk-a1aa9229aea4-00001-of-00002_research.md` |
| 2 | 262144-372461 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_sh_mask.h/chunk-a1aa9229aea4-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a1aa9229aea4-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_sh_mask.h`

Partial generated AMDGPU register bitfield header for VCN 2.5. It defines `*_SHIFT` and `*_MASK` constants for memory-mapped hardware registers, grouped by `addressBlock` comments. This chunk contains no functions or types, only preprocessor constants used by driver code to compose, extract, and validate register values.

Important areas visible here:

- `uvd0_mmsch_dec`: MMSCH microcode/SRAM access, scheduler control, interrupts, VF/VMID context, mailbox, GPUIOV command/status blocks, scratch registers, VFID FIFOs, and VM busy status.
- `uvd0_jpegnpdec`: JPEG decode control, ring buffer base/read/write/size fields, decode interrupts, pitch, GFX8/GFX10 tiling/address configuration, GPCOM command/data, and soft reset.
- `uvd0_uvd_jpeg_enc_dec` and `uvd0_uvd_jpeg_enc_sclk_dec`: JPEG encode interrupt/status/control, source buffer bases, pitch, tiling/address config, GPCOM, clock-gating, scratch, and soft reset.
- `uvd0_uvd_jrbc_dec` and `uvd0_uvd_jrbc_enc_dec`: JPEG ring buffer controller fields for decode and encode, including RB/IB pointers, sizes, condition-read timers, urgent priority, status/error bits, preemption commands, and fence data.
- `uvd0_uvd_jmi_dec`: JPEG memory interface control, VMID assignment, 64-bit BAR low/high address fields, swap controls, perf counters, preemption VMIDs, JPEG2 memory controls, and JMI reset/control.
- `uvd0_uvd_jpeg_common_*`: common JPEG interrupt aggregation, IH metadata routing, clock gating/status, memory light/deep/shutdown controls, soft reset, and perf-bank counters.
- `uvd0_uvd_pg_dec`: UVD/JPEG power-gating state/configuration, dynamic power-gating LMA access, pause/ack handshakes, scratch registers, page-fault status/clear bits, address config, and general-purpose counters.
- `uvd0_uvddec`: core UVD status, encoder pipe busy bits, soft reset/status, clock gating/status/control, SUVD clock gating, GPCOM VCPU/SYS command/data, VCPU/SYS interrupt enable/status/ack, master interrupt enable, job/context IDs, and ring buffer base/size/pointer registers. The chunk ends mid-definition at `UVD_RB_ARB_CTRL__RBC_DIS_MASK`.

Dependencies are implicit: consumers must include the companion register address header for actual register offsets and use AMDGPU register access helpers/macros elsewhere. These constants depend on exact VCN 2.5 hardware layout; they are not portable ABI definitions.

Integration role: this header is low-level hardware interface data for AMD DRM VCN initialization, ring setup, interrupt handling, power management, virtualization/SR-IOV, JPEG encode/decode, and command submission paths. The naming convention encodes `REGISTER__FIELD__SHIFT/MASK`, enabling reusable bit manipulation without hard-coded literals in driver logic.

Risks and gotchas:

- Bitfield mistakes are hardware-facing: a wrong mask/shift can corrupt register programming, break reset/power sequencing, misroute interrupts, or cause GPU hangs.
- Many fields are paired enable/status/ack variants with identical bit positions; mixing `_EN`, `_STATUS`, and `_ACK` symbols would compile but change behavior.
- Address and pointer masks commonly imply alignment, e.g. ring/base fields shifted by `0x4` or `0x6`; callers must preserve required alignment.
- Several names appear typo-preserved from generated specs, such as `FUNCTINO_ID`; renaming would break existing references.
- `L`-suffixed masks are C long constants. On normal kernel targets this is fine, but generated constants should still be treated as register-width values.
- This is a partial chunk, so the include guard close and remaining definitions are not visible.

Study notes: read this file as a hardware register schema, not hand-authored logic. Map a driver operation to register groups: ring setup uses `RB_BASE/RPTR/WPTR/SIZE`, interrupts use `*_INT_EN/STATUS/ACK`, reset uses `*_SOFT_RESET`, clock/power management uses `CGC_*` and `PGFSM/POWER_STATUS`, and virtualization uses `VMID`, `VF`, mailbox, and GPUIOV fields.

### Chunk 2: `chunk-a1aa9229aea4-00002-of-00002`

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
