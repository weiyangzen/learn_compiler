## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_sh_mask.h`

**Purpose:**  
This is an AMD GPU SDMA2 register bitfield header for the `sdma2_sdma2dec` address block. It defines C preprocessor constants for register field shifts and masks, used to encode, decode, and update SDMA2 MMIO register values safely.

**Important symbols/configuration:**  
The file is entirely macro definitions following the pattern:

- `SDMA2_<REGISTER>__<FIELD>__SHIFT`
- `SDMA2_<REGISTER>__<FIELD>_MASK`

Major visible register groups include:

- Microcode and VM setup: `SDMA2_UCODE_ADDR`, `SDMA2_UCODE_DATA`, `SDMA2_VM_CNTL`, `SDMA2_VM_CTX_LO/HI`, `SDMA2_VM_CTX_CNTL`.
- Virtualization/SR-IOV controls: `SDMA2_ACTIVE_FCN_ID`, `SDMA2_VIRT_RESET_REQ`, `SDMA2_VF_ENABLE`, `SDMA2_GPU_IOV_VIOLATION_LOG`, `SDMA2_GPU_IOV_VIOLATION_LOG2`.
- Public register type bitmaps: `SDMA2_PUB_REG_TYPE0` through `TYPE3`, plus context register type maps.
- Power/clock/control: `SDMA2_POWER_CNTL`, `SDMA2_CLK_CTRL`, `SDMA2_CNTL`, `SDMA2_ULV_CNTL`.
- Status and debug: `SDMA2_STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `ERROR_LOG`, `F32_CNTL`, `F32_COUNTER`.
- UTCL1/MMU-related fields: `SDMA2_UTCL1_CNTL`, watermarks, read/write status, invalidation, XNACK, timeout, page config.
- Ring buffer and indirect buffer contexts for multiple queues: `GFX`, `PAGE`, and `RLC0` through visible `RLC5`, each repeating RB/IB/control/status/doorbell/mid-command definitions.

**Dependencies:**  
No includes or type dependencies are visible. Consumers depend only on macro names and integer constants. The file has an include guard `_sdma2_4_2_2_SH_MASK_HEADER`.

**Integration role:**  
This header is ABI/binary-tooling relevant because the masks and shifts encode hardware register layout. AMDGPU driver code can combine these with register address headers and helper macros to program SDMA2 engines, configure queues, poll status, handle VM/UTCL1 faults, manage doorbells, and decode hardware state.

**Risks:**  
Incorrect values here would directly corrupt hardware register programming. Risks include wrong bit shifts, masks that overlap or omit fields, stale definitions versus the actual ASIC revision, and misuse of reserved bits. Several queue families share repeated layouts; copy-paste consistency is important. The chunk is partial and ends at `//SDM`, so later definitions and the closing include guard are not visible.

**Study notes:**  
Treat this as generated or register-spec-derived data, not hand-authored logic. When using a field, apply the mask after shifting and preserve unrelated bits in read-modify-write paths. Pay special attention to address fields with alignment shifts, such as `ADDR__SHIFT 0x2` or `0x5`, and to status fields whose masks cover multi-bit states rather than simple booleans.
