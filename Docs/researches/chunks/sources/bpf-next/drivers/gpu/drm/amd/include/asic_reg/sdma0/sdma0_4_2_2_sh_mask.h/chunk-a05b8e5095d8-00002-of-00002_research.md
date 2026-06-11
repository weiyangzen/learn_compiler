## Partial: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_2_sh_mask.h`

**Purpose:** Defines bitfield shift and mask macros for AMD SDMA0 4.2.2 register fields. This chunk covers the tail of RLC5 plus full-looking repeated blocks for SDMA0 RLC6 and RLC7 queue/context registers.

**Important symbols/configuration:** Macros follow `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Covered register groups include ring buffer control/base/read/write pointers, write-pointer polling, IB control/base/size, context status, doorbell status/log/offset, watermark, CSA address, preempt, AQL control, minor pointer update, and mid-command data/control. RLC6 and RLC7 blocks are structurally identical in this visible chunk.

**Dependencies:** No includes or code dependencies are visible in the chunk. The final `#endif` indicates this is inside an include guard from an earlier chunk. These macros depend on matching register-offset definitions elsewhere to be useful.

**Integration role:** This is hardware ABI/binary-tooling-relevant register metadata for the AMDGPU kernel driver. Driver code can use these constants to set or extract exact SDMA register fields without hardcoding bit positions at call sites.

**Risks:** Values are hardware-contract sensitive; a wrong shift or mask can corrupt queue setup, doorbell handling, context switching, preemption, or writeback behavior. Many address fields require alignment, visible through low-bit shifts such as `ADDR__SHIFT 0x2` or `0x5`; callers must not pass raw unaligned addresses without applying the expected encoding. The `L` suffix means constants are `long`, so consumers should be careful with signedness and width assumptions in 32-bit versus 64-bit builds.

**Study notes:** Treat this file as generated register specification data, not hand-authored logic. The repeated RLC6/RLC7 pattern is useful for comparing queue instances and spotting accidental divergence. Key control surfaces to understand are `RB_CNTL`, `IB_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, and `MIDCMD_CNTL`, since they describe queue enablement, indirect-buffer execution, scheduling/preemption state, host notification, and mid-command save/restore state.
