## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

**Purpose:** Partial generated AMD GPU register bitfield header for GC 11.5.0. This chunk defines `*_SHIFT` and `*_MASK` macros used to encode/decode 32-bit register fields for graphics, command processor, shader, cache, virtual memory, power, throttling, and performance-control blocks.

**Important symbols/configuration:**
- Color buffer fields: `CB_COLOR7_INFO`, `CB_COLOR7_ATTRIB`, `CB_COLOR7_FDCC_CONTROL`, `CB_COLOR*_BASE_EXT`, `CB_COLOR*_DCC_BASE_EXT`, `CB_COLOR*_ATTRIB2/3`.
- Command processor controls: `CP_MEC_CNTL`, `CP_ME_CNTL`, `CP_FETCHER_SOURCE`, `CP_HPD_*`.
- Graphics register broker: `GRBM_GFX_CNTL`, `GRBM_NOWHERE`.
- Primitive/scissor/binning controls: `PA_SC_VRS_SURFACE_CNTL`, `PA_SC_ENHANCE[_1..4]`, `PA_SC_BINNER_*`, `PA_SC_FIFO_SIZE`, `PA_SC_PACKER_WAVE_ID_CNTL`, `PA_PH_*`.
- Shader/SQ fields: `SQ_RUNTIME_CONFIG`, `SQ_DEBUG_STS_GLOBAL`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, trap address registers `SQ_SHADER_TBA_*` and `SQ_SHADER_TMA_*`.
- SPI/resource controls: `SPI_GDBG_*`, `SPI_ARB_CNTL_0`, `SPI_FEATURE_CTRL`, `SPI_SHADER_RSRC_LIMIT_CTRL`, `SPI_COMPUTE_WF_CTX_SAVE_STATUS`, and truncated `SPI_RESOURCE_RESERVE_CU_*`.
- Cache/TCP/GCR/UTCL1 controls: `TCP_INVALIDATE`, `TCP_STATUS`, `TCP_CNTL`, `TCP_CNTL2`, `UTCL1_CTRL_*`, `GCR_*`.
- Power/CAC/DIDT/throttle fields: `DIDT_EDC_*`, `GC_CAC_*`, `SE_CAC_*`, `GC_EDC_*`, `GC_THROTTLE_*`, `PCC_*`, `PWRBRK_*`.

**Dependencies:** No includes, functions, structs, or runtime code are visible in this chunk. The macros depend only on the C preprocessor and integer constant expressions. The `L` suffix makes masks long integer constants.

**Integration role:** Driver code can combine these masks and shifts with register read/write helpers to set individual hardware fields without hardcoding bit positions. The repeated per-instance forms, such as `CB_COLOR0_*` through `CB_COLOR7_*`, support programming multiple render targets or hardware instances with consistent field layouts.

**Risks:**
- This is ABI/hardware-interface-sensitive: incorrect masks or shifts can program reserved or control bits and cause GPU hangs, bad rendering, power throttling issues, or broken debugging state.
- Many masks cover reserved/spare fields, for example `RSVD`, `UNUSED`, and `SPARE_BITS`; callers should avoid writing these unless explicitly required by hardware documentation.
- Several control names imply halt/reset/stall/cache invalidation behavior (`*_RESET`, `*_HALT`, `*_STALL_*`, `TCP_INVALIDATE`, `GCR_CMD_STATUS`), so misuse can affect command processing or memory coherency.
- Chunk starts and ends mid-file; the opening line is truncated and `SPI_RESOURCE_RESERVE_CU_3` is incomplete, so this view is not sufficient to validate the whole header.

**Study notes:**
- Macro naming follows `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Field width can be derived from the mask; field placement from the shift.
- Address block comments group registers by hardware decoder scope: `gc_pfvf_*`, `gc_pfonly_*`, and `gc_pfonly2_*`.
- Full-width data registers commonly use shift `0x0` and mask `0xFFFFFFFFL`; narrow control fields often occupy single bits or compact packed ranges.
