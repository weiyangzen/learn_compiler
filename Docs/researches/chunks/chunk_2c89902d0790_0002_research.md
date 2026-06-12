# Chunk Research: chunk_2c89902d0790_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 2419-4817

## Scope

This chunk is a middle slice of the generated AMD GC 9.0 shader/register field mask header. It exports C preprocessor constants for register bit positions and masks. The range starts inside the `SQC_DSM_CNTLB` field list and ends inside the `GDS_EDC_OA_DED` field list.

The content is data-only. It defines 2,181 `#define` macros in this range: 1,086 `__SHIFT` macros and 1,095 `_MASK` macros. There are no functions, structs, enums, inline helpers, conditionals, loops, or executable C statements.

## APIs And Data Defined

The exported API is the set of macro names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Consumers use these macros with register read/write helpers or field packing helpers to construct and decode 32-bit MMIO register values for GC 9 ASICs.

Visible register families include:

- `SQC_DSM_CNTLB`, `SQC_DSM_CNTL2`, `SQC_DSM_CNTL2A`, and `SQC_DSM_CNTL2B`: scalar query/cache DSM error injection, single-write enable, injection delay, and instruction/data FIFO/RAM target fields.
- `SQC_EDC_FUE_CNTL`, `SQC_EDC_CNT2`, and `SQC_EDC_CNT3`: SQC fatal uncorrectable error flags/enables and SEC/DED/SED counters for instruction/data bank A/B structures and UTCL1/FIFO paths.
- `SQ_REG_TIMESTAMP`, `SQ_CMD_TIMESTAMP`, `SQ_IND_INDEX`, `SQ_IND_DATA`, `SQ_CMD`, `SQ_TIME_HI`, and `SQ_TIME_LO`: shader queue timestamp, command, indirect index/data, and timer fields. `SQ_IND_INDEX` is a direct wave/register addressing interface with `WAVE_ID`, `SIMD_ID`, `INDEX`, `THREAD_ID`, `FORCE_READ`, `AUTO_INCR`, and `PEND` bits.
- `SQ_DS_*`, `SQ_EXP_*`, `SQ_FLAT_*`, `SQ_GLBL_*`, `SQ_INST`, `SQ_MIMG_*`, `SQ_MTBUF_*`, `SQ_MUBUF_*`, `SQ_SCRATCH_*`, `SQ_SMEM_*`, `SQ_SOP*`, `SQ_VINTRP`, `SQ_VOP*`, `SQ_VOP_DPP`, and `SQ_VOP_SDWA*`: decoded shader instruction word fields for DS, export, flat/global memory, image/buffer, scalar, vector, DPP, and SDWA instruction formats.
- `SQ_LB_*`: SQ load-balancer counter control, data, selector, and per-CU counter fields.
- `SQ_EDC_*` and `SQ_EDC_FUE_CNTL`: shader core EDC SEC/DED counters, error info, block FUE flags, and FUE interrupt enables.
- `SQ_THREAD_TRACE_WORD_*`: packed thread-trace decode words for common/event/inst/issue/misc/perf/reg/timestamp/wave records, including continuation words for PC, userdata, perf, and timestamp data.
- `SQ_BUF_RSRC_WORD*`, `SQ_IMG_RSRC_WORD*`, `SQ_IMG_SAMP_WORD*`, `SQ_FLAT_SCRATCH_WORD*`, and `SQ_M0_GPR_IDX_WORD`: buffer/image/sampler resource descriptor fields, flat scratch base/size fields, and M0 GPR index fields.
- `SQC_ICACHE_UTCL1_CNTL*`, `SQC_DCACHE_UTCL1_CNTL*`, and `SQC_*_UTCL1_STATUS`: SQC instruction/data UTCL1 cache behavior, address-clamp mode, invalidation behavior, ATC/L1 policy fields, and status bits.
- `gc_shsdec` address block: `SX_DEBUG_BUSY*`, `SX_DEBUG_1`, `SPI_PS_MAX_WAVE_ID`, `SPI_START_PHASE`, `SPI_GFX_CNTL`, `SPI_DEBUG_READ`, `SPI_DSM_CNTL*`, `SPI_EDC_CNT`, `SPI_DEBUG_BUSY`, `SPI_CONFIG_PS_CU_EN`, wavefront lifetime control/limits/status, SPI load-balancer/debug data, static CU masks, GDS credits, SX export/scoreboard buffer sizes, CSQ wave active counts, trap-screen base/mask/GPR registers, and BCI/SPIS debug reads.
- `gc_tpdec` address block: `TD_CNTL`, `TD_STATUS`, `TD_DSM_CNTL*`, `TD_SCRATCH`, `TA_CNTL`, `TA_CNTL_AUX`, `TA_STATUS`, and `TA_SCRATCH` fields for texture data/address control, status, error injection, determinism disables, anisotropy behavior, and busy/FIFO status.
- `gc_gdsdec` address block: `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE2`, `GDS_PROTECTION_FAULT`, `GDS_VM_PROTECTION_FAULT`, `GDS_EDC_CNT`, `GDS_EDC_GRBM_CNT`, and the beginning of `GDS_EDC_OA_DED`.

## Control Flow

There is no runtime control flow in this chunk. The only order is textual: generated register comment, followed by one or more `__SHIFT` macros, followed by corresponding `_MASK` macros for that register.

The indirect consuming flow is:

1. A GC 9 driver source includes `gc_9_0_offset.h`, `gc_9_0_sh_mask.h`, and sometimes `gc_9_0_default.h`.
2. Driver code selects a register offset from the offset header.
3. It builds or decodes a 32-bit value using these shift/mask macros, usually through `REG_SET_FIELD`, `REG_GET_FIELD`, explicit shift/or expressions, or direct mask tests.
4. The value is written to or read from GC hardware through MMIO helpers such as `RREG32`, `WREG32`, `SOC15_REG_OFFSET`, or KFD/amdgpu register access wrappers.

Concrete control-flow use visible for this chunk is wave-register inspection in `amdgpu/gfx_v9_0.c`, where `SQ_IND_INDEX__WAVE_ID__SHIFT`, `SQ_IND_INDEX__SIMD_ID__SHIFT`, `SQ_IND_INDEX__INDEX__SHIFT`, `SQ_IND_INDEX__THREAD_ID__SHIFT`, `SQ_IND_INDEX__FORCE_READ_MASK`, and `SQ_IND_INDEX__AUTO_INCR_MASK` are combined before reading `SQ_IND_DATA`.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It creates compile-time constants only.

State affected by consumers includes:

- SQC and SQ error-injection and EDC/FUE accounting state through DSM and EDC fields.
- Shader wave/register debug state through `SQ_IND_INDEX`, `SQ_IND_DATA`, `SQ_CMD`, and timestamp/timer registers.
- Instruction decode and trace interpretation state in tooling or debug paths through `SQ_*` instruction-format and `SQ_THREAD_TRACE_WORD_*` field layouts.
- Resource descriptor interpretation for buffer, image, sampler, and flat scratch descriptors.
- UTCL1 cache/TLB configuration and status interpretation for SQC instruction and data paths.
- SPI/SX shader-processor state, including debug-busy status, wave lifetime tracking, CU enable/static masks, GDS credits, export/scoreboard sizing, CSQ active wave counts, and trap-screen address/mask limits.
- Texture pipe state for TD/TA control, error injection, determinism controls, and busy/FIFO status.
- GDS status, protection fault reporting, VM protection fault reporting, EDC counters, and the beginning of ordered-append DED reporting.

Because masks encode hardware-visible bit ownership, a wrong macro can preserve, clear, or set the wrong hardware field even when the C expression compiles cleanly.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`.
- Matching reset/default values are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h`.
- Direct include users of `gc_9_0_sh_mask.h` visible in this tree include:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`
  - `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`
- Several macro names in this chunk also exist in later GC generations, so cross-generation files such as `gfx_v10_0.c`, `gfx_v11_0.c`, and `gfx_v12_*.c` use analogous `SQ_IND_INDEX` fields from their own generation headers. That pattern confirms the intended usage but is not a GC9 dependency.

## Risks And Invariants

- The file is generated hardware contract data. Manual edits to numeric shifts or masks can introduce silent MMIO misprogramming with no compiler warning.
- Shift and mask pairs must stay consistent. The line range has an uneven count because it starts and ends inside register definitions; this is a chunk-boundary artifact, not necessarily a source-file error.
- Repeated indexed families must keep exact numbering and width conventions, such as `SQ_DS_0/1`, `SQ_EXP_0/1`, `SQ_MIMG_0/1`, `SQ_BUF_RSRC_WORD0-3`, `SQ_IMG_RSRC_WORD0-7`, `SQ_IMG_SAMP_WORD0-3`, `SPI_WF_LIFETIME_LIMIT_0-9`, `SPI_WF_LIFETIME_STATUS_0-20`, and `SPI_CSQ_WF_ACTIVE_COUNT_0-7`.
- Several logical views share the same underlying register offsets in the offset header, especially `SQ_THREAD_TRACE_WORD_*` entries. Consumers must pick the field layout matching the trace record type, not just the numeric address.
- Many masks occupy high bits (`0x80000000L`, `0xFFFF0000L`, `0xFFFFFFFFL`) or reserved/unused fields. Treating those as signed integers or clearing reserved bits without following hardware docs can change behavior.
- Debug, DSM, and EDC fields are operationally sensitive. Accidentally enabling error injection, changing injection delay, or altering FUE interrupt enables can create hard-to-diagnose GPU faults.
- Protection fault macros split cause bits from encoded IDs and addresses. Misinterpreting `SH_ID`, `CU_ID`, `SIMD_ID`, `WAVE_ID`, `VMID`, or `ADDRESS` fields can make diagnostics point at the wrong unit or VM.
- This header has no include-time assertions that masks are non-overlapping or match shifts. Validation depends on generator correctness and cross-checking against offset/default headers or ASIC documentation.

## Unresolved Cross-Chunk References

- The `SQC_DSM_CNTLB` register begins before line 2419. This chunk sees only its later shift fields and masks; earlier fields are in the previous chunk.
- `SQC_DSM_CNTLA` is immediately before this range and is structurally parallel to `SQC_DSM_CNTLB`; full SQC DSM interpretation requires the previous chunk.
- The `GDS_EDC_OA_DED` register continues after line 4817. This chunk includes its shifts and early masks, while the remaining masks and following `GDS_DSM_CNTL` fields are in the next chunk.
- Address-level interpretation requires `gc_9_0_offset.h`; this chunk names fields but not the MMIO addresses or base indices.
- Reset-value interpretation requires `gc_9_0_default.h`; this chunk says where bits live but not which values hardware starts with.
- The generator source or ASIC register database is not present in this chunk, so the authoritative meaning of reserved fields, unused masks, and hardware errata-sensitive fields remains external.
