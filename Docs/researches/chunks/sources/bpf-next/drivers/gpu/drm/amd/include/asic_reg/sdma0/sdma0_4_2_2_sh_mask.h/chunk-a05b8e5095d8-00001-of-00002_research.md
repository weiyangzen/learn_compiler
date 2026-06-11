## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_2_sh_mask.h` (chunk 1/2)

**Purpose**  
Header-only register bitfield map for AMD `SDMA0` hardware, variant `4_2_2`. It defines `*_SHIFT` and `*_MASK` macros for MMIO register fields, so driver code can pack/unpack register values without hardcoding bit positions. This is ABI-relevant hardware description rather than algorithmic code.

**Important symbols / configuration shape**  
- Include guard: `_sdma0_4_2_2_SH_MASK_HEADER`.
- Naming convention is uniform: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Early blocks cover microcode and VM plumbing:
  - `SDMA0_UCODE_ADDR`, `SDMA0_UCODE_DATA`
  - `SDMA0_VM_CNTL`, `SDMA0_VM_CTX_LO/HI`, `SDMA0_VM_CTX_CNTL`
  - `SDMA0_ACTIVE_FCN_ID`, `SDMA0_VIRT_RESET_REQ`, `SDMA0_VF_ENABLE`
- Context/public register grouping metadata:
  - `SDMA0_CONTEXT_REG_TYPE{0..3}`
  - `SDMA0_PUB_REG_TYPE{0..3}`
  These look like register-presence bitmaps for save/restore or virtualization/context-switch logic.
- Core engine control/status areas:
  - `SDMA0_POWER_CNTL`, `SDMA0_CLK_CTRL`, `SDMA0_CNTL`, `SDMA0_CHICKEN_BITS`
  - `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_STATUS2_REG`, `SDMA0_STATUS3_REG`
  - `SDMA0_PHASE{0,1,2}_QUANTUM`, `SDMA_POWER_GATING`
- Memory translation / fault handling:
  - `SDMA0_UTCL1_*` control, watermark, invalidate, XNACK, timeout, page config, read/write status
  - `SDMA0_GPU_IOV_VIOLATION_LOG{,2}` for SR-IOV / isolation faults
- Queue/ring contexts are repeated by engine class:
  - `GFX_*`
  - `PAGE_*`
  - `RLC0_*` through visible `RLC5_*`
  Each cluster includes RB/IB control, base pointers, doorbells, CSA addresses, preemption, mid-command state, and status.

**Dependencies**  
- Pure preprocessor header; no functions, structs, or inline helpers in this chunk.
- Meant to be consumed by AMDGPU DRM source that already knows register addresses and read/write primitives.
- Depends conceptually on companion headers defining register offsets; this file only describes bit layout.

**Integration role**  
- Sits at the hardware interface boundary for the SDMA engine.
- Supports:
  - register programming during init/resume
  - queue setup for graphics/page/RLC rings
  - context switching and preemption
  - VM/TLB invalidation and XNACK diagnostics
  - power/clock gating policy
  - SR-IOV virtualization bookkeeping
- Repetition across `GFX`, `PAGE`, and `RLCn` suggests common queue-management code can reuse patterns while switching register bases.

**Risks**  
- High blast radius: a wrong shift/mask silently programs the wrong hardware bits.
- Many fields expose reserved bits; callers must preserve/avoid them.
- Alignment-sensitive address fields are encoded by nonzero shifts (`ADDR` often shifted by `2` or `5`), so raw addresses cannot be written directly.
- Repeated register families (`GFX`, `PAGE`, `RLC0..5`) make copy/paste mixups likely.
- Virtualization and fault-reporting fields (`VFID`, `VMID`, IOV violation logs) are security-sensitive.
- This chunk is truncated mid-definition (`SDMA0_RLC5_CSA_ADDR_...`), so later ring families or closing macros are not visible here.

**Study notes**  
- Read this as a register schema, not business logic.
- Best entry points for understanding runtime behavior:
  - `SDMA0_CNTL` for top-level feature toggles
  - `SDMA0_STATUS_REG` and `SDMA0_STATUS{1,2,3}_REG` for engine state
  - `SDMA0_GFX_*` as the canonical ring programming template
  - `SDMA0_UTCL1_*` for VM fault/invalidation flow
- The `*_REG_TYPE*` bitmaps are worth correlating with context save/restore code elsewhere; they likely define which registers belong to each context/public set.
- The visible structure strongly suggests generated ASIC metadata; if modifying consumers, prefer using these macros rather than literal bit constants.
