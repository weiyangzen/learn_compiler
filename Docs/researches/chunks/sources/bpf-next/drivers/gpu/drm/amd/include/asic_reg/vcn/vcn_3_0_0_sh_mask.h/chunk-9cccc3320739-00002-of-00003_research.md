## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h`

Partial chunk of an AMD DRM VCN 3.0.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. No executable code, types, functions, includes, or conditional compilation are visible.

**Purpose:** provide bit positions and masks for programming VCN/UVD hardware registers. The visible chunk covers soft reset, clock gating, interrupt routing/status/acknowledge, ring buffer setup, VCPU cache/non-cache layout, MPC/RBC controls, LMI memory interface windows, VMID fields, memory power-state controls, scratch registers, and memcheck interrupt/error fields.

**Important symbols/configuration:**
- Reset/control: `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_VCPU_CNTL`, `UVD_ENGINE_CNTL`.
- Clock gating: `UVD_CGC_GATE`, `UVD_CGC_STATUS`, `UVD_CGC_CTRL`, `UVD_SUVD_CGC_*`, `UVD_CGC_MEM_*`, with per-block masks for `SYS`, `UDEC`, `MMSCH`, `MPC`, `MIF`, `VCPU`, codec-specific AV1/VP9/HEVC/H264 paths, and memory LS/DS/SD enable bits.
- Interrupts: paired enable/status/ack masks for `UVD_VCPU_INT_*`, `UVD_SYS_INT_*`, `UVD_SUVD_INT_*`, `UVD_ENC_VCPU_INT_*`, plus secondary `*_INT_*2` registers.
- Command/mailbox paths: `UVD_GPCOM_VCPU_*`, `UVD_GPCOM_SYS_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`, `UVD_IOV_MAILBOX*`.
- Ring buffers: `UVD_RB_BASE_LO/HI`, `UVD_RB_SIZE`, `UVD_RB_RPTR/WPTR`, repeated for rings 2-4, output ring, audio ring, and RBC ring/IB controls.
- Memory/LMI: many `*_64BIT_BAR_LOW/HIGH` fields split addresses into low/high 32-bit halves; VMID and coherency controls appear in `UVD_LMI_*_VMID`, `UVD_LMI_CTRL`, `UVD_LMI_CTRL2`, `UVD_LMI_MMSCH_CTRL`.
- Diagnostics/perf: `UVD_VERSION`, `UVD_MPEG2_ERROR`, `UVD_LMI_STATUS`, `UVD_LMI_PERFMON_*`, `UVD_MEMCHECK_SYS_INT_*`.

**Dependencies:** none are visible inside this chunk beyond the C preprocessor. Consumers must combine these masks/shifts with matching register address definitions from other headers or source files not shown here.

**Integration role:** this file is an ABI/binary-tooling-relevant hardware contract layer. Driver code can form register values by shifting field values by `__SHIFT`, masking with `_MASK`, and using MMIO register access helpers elsewhere. The `addressBlock:` comments divide the generated definitions by hardware block, including `uvd0_ecpudec`, `uvd0_uvd_mpcdec`, `uvd0_uvd_rbcdec`, `uvd0_lmi_adpdec`, and `uvdctxind`.

**Risks:** bit positions and masks are hardware-sensitive; a single wrong value can reset, gate, interrupt, or address the wrong VCN block. Several fields cover full 32-bit values (`0xFFFFFFFFL`), so signedness and word width assumptions matter in consumers. Address low fields often require alignment, e.g. ring base low shifts by `0x6` and masks with `0xFFFFFFC0L`. The chunk begins and ends mid-file, so header guards, includes, surrounding register groups, and final completeness are not visible.

**Study notes:** read this as generated register metadata, not handwritten logic. Group related `EN`, `STATUS`, and `ACK` registers together when tracing interrupt flows. For memory programming, track low/high BAR pairs, VMID fields, coherency bits, and swap controls as one configuration set. For ring-buffer behavior, compare base/size/read/write pointer masks across normal, RBC, output, audio, and numbered rings.
