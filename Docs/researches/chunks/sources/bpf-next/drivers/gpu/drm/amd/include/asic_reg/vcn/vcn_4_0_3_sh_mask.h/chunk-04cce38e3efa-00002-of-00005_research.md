## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`

**Purpose:** Partial view of an AMDGPU VCN 4.0.3 ASIC register shift/mask header. It defines C preprocessor constants for hardware register bitfields: each field generally has `__SHIFT` and `__MASK` macros used to encode, decode, set, clear, or test register values.

**Important symbols/configuration:**
- Large repeated `*_SUVD_CGC_CTRL` blocks define clock-gating control bits for SUVD sub-blocks such as `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `SCLR`, `UVD_SC`, `ENT`, `IME`, `SITE`, `EFC`, `SAOE`, `SMPA`, `MPBE*`, AV1, next-gen SIT, FBC clocks, and `CDEFE`.
- Interrupt groups include `UVD_VCPU_INT_EN/STATUS/ACK`, `UVD_SYS_INT_EN/STATUS/ACK`, `UVD_SUVD_INT_*`, `UVD_ENC_VCPU_INT_*`, and secondary `*2` interrupt registers.
- Command/mailbox interfaces include `UVD_GPCOM_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`, `UVD_IOV_MAILBOX`, and response/context IDs.
- Ring-buffer and command submission fields include `UVD_RB_BASE_*`, `UVD_RB_SIZE*`, `UVD_RBC_RB_CNTL`, `UVD_RBC_*`, `UVD_JOB_START`, and `UVD_JOB_DONE`.
- Reset and power/status fields include `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_STATUS`, `UVD_FW_POWER_STATUS`, and several `*_CGC_STATUS` registers.
- Address/memory-interface blocks define many low/high 64-bit BAR register halves for LMI clients, plus VCPU cache/noncache offsets and sizes.
- MPC decode-related registers include swap control, performance counters, pitch, mux/ALU selection, and indirect index/data access.

**Dependencies:** This chunk has no includes, types, functions, or runtime logic. It depends only on the C preprocessor. In practice, these macros are ABI-level companions to register address definitions and AMDGPU register access helpers, but the corresponding address header and call sites are not visible in this chunk.

**Integration role:** The file is a hardware contract layer. Driver code can combine an address macro from another header with these masks/shifts to perform register programming for VCN firmware control, video ring buffers, interrupt routing/acknowledgment, clock gating, reset sequencing, memory BAR setup, and decode/encode status handling.

**Risks:**
- This chunk starts and ends mid-file, so the first and last macro groups are incomplete.
- Many registers have similar names but not identical layouts; for example enable/status/ack fields and secondary interrupt registers should not be mechanically assumed equivalent.
- High-bit masks such as `0x80000000L` use `L`; consumers should avoid signedness surprises when composing values.
- Alignment-sensitive fields are encoded through masks such as `0xFFFFFFC0L` and shifts like `0x6`; writing raw addresses without respecting masked low bits would corrupt register programming.
- Reserved/gap bits are visible in several layouts; callers must preserve unrelated bits during read-modify-write sequences.

**Study notes:** Treat this as generated or specification-derived register metadata. The useful reading pattern is to group macros by comment header, then map each register to its operational area: CGC clock gating, interrupt handling, ring buffers, reset/status, VCPU firmware memory, MPC decode, RBC command processing, or LMI memory windows. Do not simplify repeated blocks unless verified against the full hardware spec or generated source.
