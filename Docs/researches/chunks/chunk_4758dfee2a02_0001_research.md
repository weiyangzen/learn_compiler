# Chunk Research: chunk_4758dfee2a02_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_enum.h`
Line range: 1-4750

## Scope And Role

This chunk is the opening and large middle slice of the generated AMD GFX 8.0 enum header. It contains the file license, include guard opening, 140 visible `typedef enum` declarations, and 1,447 visible `#define` constants. There are no functions, structs, executable statements, or mutable data.

The API surface is numeric hardware vocabulary for AMD GCN/GFX8 register fields, packet encodings, shader-resource descriptors, texture/vertex formats, cache operations, counter selectors, queue identifiers, and thread-trace/debug encodings. Consumers include the matching GFX8 register offset and mask headers to write actual registers or memory queue descriptors; this file supplies the enum values inserted into those fields.

The requested range begins at the top of the file and ends in the middle of `typedef enum TCC_PERF_SEL`, at `TCC_PERF_SEL_CLIENT120_REQ = 0xf8`. The enum closes after this chunk at line 4758, so the requested slice is not independently syntactically complete.

## APIs And Data Defined

Header framing:

- Lines 1-22 carry the AMD/MIT-style generated-register documentation license comment.
- Lines 24-25 open the `GFX_8_0_ENUM_H` include guard. The matching `#endif` is outside this chunk.

Color buffer, render target, and blend enums:

- `SurfaceNumber`, `SurfaceSwap`, `CBMode`, `RoundMode`, and `SourceFormat` describe render-target number formats, byte/channel swap modes, CB operation modes, rounding behavior, and export-source packing.
- `BlendOp`, `CombFunc`, and `BlendOpt` provide blend factors, blend combine functions, and fixed blend-optimization selectors.
- `CmaskCode` and `CmaskAddr` define CMASK clear/compression codes and CMASK addressing modes.
- `CBPerfSel`, `CBPerfOpFilterSel`, and `CBPerfClearFilterSel` expose a large set of color-buffer performance counter selectors, operation filters, and clear filters.

Command processor and queue identifiers:

- `CP_RING_ID`, `CP_PIPE_ID`, and `CP_ME_ID` enumerate compute-ring, pipe, and micro-engine identifiers.
- `SPM_PERFMON_STATE`, `CP_PERFMON_STATE`, and `CP_PERFMON_ENABLE_MODE` define performance-monitor state-machine and enable modes.
- `CPG_PERFCOUNT_SEL`, `CPF_PERFCOUNT_SEL`, and `CPC_PERFCOUNT_SEL` provide performance counter event selections for CP graphics, fetch, and compute front-end blocks.
- `CP_ALPHA_TAG_RAM_SEL` names CP alpha tag RAM destinations.
- The macro block at lines 681-705 defines CP/queue status and address-space constants: semaphore test outcomes, IQ message/interrupt types, `VMID_SZ`, config/uconfig/persistent/context register-space boundaries.

Depth, stencil, and DB performance data:

- `ForceControl`, `ZSamplePosition`, `ZOrder`, `ZpassControl`, `ZModeForce`, `ZLimitSumm`, `CompareFrag`, `StencilOp`, `ConservativeZExport`, and `DbPSLControl` define depth/stencil comparison, ordering, z-pass, forced z-mode, stencil operations, conservative-Z export, and PSL control values.
- `PerfCounter_Vals`, `RingCounterControl`, `PixelPipeCounterId`, and `PixelPipeStride` define DB/pixel-pipe performance selections and addressing/stride helpers.
- `GB_EDC_DED_MODE` and `GB_TILING_CONFIG_TABLE_SIZE`/`GB_TILING_CONFIG_MACROTABLE_SIZE` define graphics-block error correction and tiling table sizing constants.

GRBM, rasterizer, and scan converter selections:

- `GRBM_PERF_SEL` plus `GRBM_SE0_PERF_SEL` through `GRBM_SE3_PERF_SEL` define global graphics register bus manager performance events and shader-engine-specific selections.
- `SU_PERFCNT_SEL` and `SC_PERFCNT_SEL` define setup unit and scan converter performance events.
- `SePairXsel`, `SePairYsel`, `SePairMap`, `SeXsel`, `SeYsel`, `SeMap`, `ScXsel`, `ScYsel`, `ScMap`, `PkrXsel2`, `PkrXsel`, `PkrYsel`, `PkrMap`, `RbXsel`, `RbYsel`, `RbXsel2`, and `RbMap` encode shader-engine, scan-converter, packer, and render-backend mapping selectors.

SPI and shader-processor enums:

- `CSDATA_TYPE` plus width macros define command-stream data typing and bit widths.
- `SPI_SAMPLE_CNTL`, `SPI_FOG_MODE`, `SPI_PNT_SPRITE_OVERRIDE`, and `SPI_PERFCNT_SEL` cover shader processor interpolator/sample controls, fog behavior, point-sprite overrides, and SPI performance events.
- `SPI_SHADER_FORMAT` and `SPI_SHADER_EX_FORMAT` define shader export packing formats.
- `CLKGATE_SM_MODE` and `CLKGATE_BASE_MODE` define clock-gating modes.

SQ texture/resource/debug/performance data:

- `SQ_TEX_CLAMP`, `SQ_TEX_XY_FILTER`, `SQ_TEX_Z_FILTER`, `SQ_TEX_MIP_FILTER`, `SQ_TEX_ANISO_RATIO`, `SQ_TEX_DEPTH_COMPARE`, and `SQ_TEX_BORDER_COLOR` describe sampler state values.
- `SQ_RSRC_BUF_TYPE`, `SQ_RSRC_IMG_TYPE`, `SQ_RSRC_FLAT_TYPE`, `SQ_IMG_FILTER_TYPE`, and `SQ_SEL_XYZW01` define buffer/image/flat resource descriptor values and channel selectors.
- `SQ_WAVE_TYPE`, `SQ_THREAD_TRACE_TOKEN_TYPE`, `SQ_THREAD_TRACE_MISC_TOKEN_TYPE`, `SQ_THREAD_TRACE_INST_TYPE`, `SQ_THREAD_TRACE_REG_TYPE`, `SQ_THREAD_TRACE_REG_OP`, `SQ_THREAD_TRACE_MODE_SEL`, `SQ_THREAD_TRACE_CAPTURE_MODE`, `SQ_THREAD_TRACE_VM_ID_MASK`, `SQ_THREAD_TRACE_WAVE_MASK`, `SQ_THREAD_TRACE_ISSUE`, and `SQ_THREAD_TRACE_ISSUE_MASK` define wave and thread-trace packet/control encodings.
- `SQ_PERF_SEL` is a large shader queue performance-selection enum.
- `SQ_CAC_POWER_SEL`, `SQ_IND_CMD_CMD`, `SQ_IND_CMD_MODE`, `SQ_EDC_INFO_SOURCE`, `SQ_ROUND_MODE`, `SQ_INTERRUPT_WORD_ENCODING`, `ENUM_SQ_EXPORT_RAT_INST`, `SQ_IBUF_ST`, `SQ_INST_STR_ST`, `SQ_WAVE_IB_ECC_ST`, `SH_MEM_ADDRESS_MODE`, `SH_MEM_ALIGNMENT_MODE`, and `SQ_THREAD_TRACE_WAVE_START_COUNT_PREFIX` define power, indirect-command, error-source, rounding, interrupt encoding, RAT export, instruction-buffer/string/ECC, memory-address, alignment, and trace prefix constants.
- The macro block at lines 2710-4125 defines SQ indexed register-window layout (`SQIND_*` offsets/sizes), SQ address decoder ranges, dispatcher limits, max SGPR/VGPR counts, exception encodings, private instruction IDs, scalar instruction encoding masks/fields, scalar opcode constants, and SQ message IDs.

Texture, vertex, and TC data formats:

- `TEX_BORDER_COLOR_TYPE`, `TEX_CHROMA_KEY`, `TEX_CLAMP`, `TEX_COORD_TYPE`, `TEX_DEPTH_COMPARE_FUNCTION`, `TEX_DIM`, `TEX_FORMAT_COMP`, `TEX_MAX_ANISO_RATIO`, `TEX_MIP_FILTER`, `TEX_REQUEST_SIZE`, `TEX_SAMPLER_TYPE`, `TEX_XY_FILTER`, and `TEX_Z_FILTER` define texture sampler/resource descriptor fields.
- `VTX_CLAMP`, `VTX_FETCH_TYPE`, `VTX_FORMAT_COMP_ALL`, and `VTX_MEM_REQUEST_SIZE` define vertex fetch behavior.
- `TVX_DATA_FORMAT`, `TVX_DST_SEL`, `TVX_ENDIAN_SWAP`, `TVX_INST`, `TVX_NUM_FORMAT_ALL`, `TVX_SRC_SEL`, `TVX_SRF_MODE_ALL`, and `TVX_TYPE` define combined texture/vertex instruction, format, selector, endian, numeric-format, and type encodings.
- `TC_OP_MASKS`, `TC_OP`, `TC_CHUB_REQ_CREDITS_ENUM`, `CHUB_TC_RET_CREDITS_ENUM`, and `TC_NACKS` define texture-cache/cache-operation masks, read/write/atomic/flush/invalidate opcodes, CHUB credit constants, and TC NACK causes.

TCC performance selectors:

- `TCC_PERF_SEL` starts at line 4521 and is partially visible through line 4750. The visible values cover TCC cycle/busy/request, cached and uncached request classes, read/write/atomic/hit/miss/writeback/evict/stall events, memory-controller request/return/nack events, TC operation writeback/invalidate timing, MDC events, probe-filter events, and client request selectors `CLIENT0_REQ` through `CLIENT120_REQ`.
- The tail `CLIENT121_REQ` through `CLIENT127_REQ` and the closing `} TCC_PERF_SEL;` are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The values influence runtime control flow only through other driver code that includes the header:

1. A GFX8 consumer includes `gfx_8_0_enum.h` with `gfx_8_0_sh_mask.h` and register offset headers.
2. The consumer selects one of these enum constants or macros when composing a register value, a queue descriptor field, a performance-counter selector, a shader debug command, or a packet/control word.
3. The consumer writes that composed value through MMIO helpers, command packets, KFD MQD fields, SDMA setup paths, or debug/trace register accessors.
4. Hardware interprets the numeric encoding. This header contributes no validation, dispatch, branching, or side effects by itself.

Visible repository examples include KFD VI MQD setup using `MTYPE_UC`, queue and memory masks from sibling headers, KFD/GFX setup using `SH_MEM_ALIGNMENT_MODE_UNALIGNED`, and `gfx_v8_0.c` SQ indirect-register debug paths using SQ indexed register concepts. The actual read/write ordering and error handling live in those C files, not here.

## State And Data Effects

The chunk has no mutable C state. It defines compile-time constants that map directly to GPU hardware state domains:

- Render backend state: color buffer formats, swaps, blend modes, CMASK behavior, depth/stencil operations, conservative-Z, and DB/CB performance selector values.
- Command processor state: ring, pipe, ME, performance monitor, queue/IQ, semaphore, and register-space boundary values.
- Pipeline topology and counters: GRBM, shader-engine, setup, scan-converter, packer, render backend, pixel-pipe, and graphics-block tiling/error constants.
- Shader and memory state: SQ sampler/resource descriptors, wave/thread-trace encodings, shader export formats, exception IDs, instruction encodings, memory address/alignment modes, and max resource constants.
- Texture/vertex/cache state: texture sampler fields, vertex fetch fields, TVX instruction/data formats, TC operation opcodes, TC NACK causes, and TCC performance selections.

The most important state invariant is numeric fidelity. These constants are ABI-like hardware encodings. A wrong value can configure a different hardware mode, select a different performance event, misprogram a queue descriptor, decode a wave incorrectly, or issue the wrong cache operation.

## Dependencies

- Direct include users visible in this tree are:
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_vi.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_vi.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v8.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v2_4.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v3_0.c`
- Field masks and shifts come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`. This enum header usually supplies field values, while the mask header supplies bit positions.
- Register addresses come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_d.h` and related GFX8 offset headers. This chunk does not define `mm*` register addresses.
- Consumers depend on AMDGPU/KFD register helpers and macros such as `RREG32`, `WREG32`, `REG_SET_FIELD`, packet builders, and MQD structure layouts.
- Many symbol names overlap across sibling ASIC generated headers such as `gfx_8_1_enum.h` and newer `gc_*_enum.h` files. The correct dependency is ASIC-specific; same spelling does not imply interchangeable semantics across ASIC generations.

## Risks And Invariants

- Do not renumber or reorder values without regenerating from the authoritative ASIC register database. Consumers often store only the numeric encoding in hardware-visible fields.
- Some enum namespaces are very broad and have generic names such as `TC_OP`, `BlendOp`, `StencilOp`, and `TEX_DIM`; including multiple generated ASIC enum headers in one translation unit can cause redefinition conflicts.
- The requested line range ends inside `TCC_PERF_SEL`. Any per-chunk parser or report merger must combine with the following chunk before evaluating whole-file syntax.
- Reserved values are meaningful placeholders. Removing `RESERVED_*` entries can shift human interpretation of later values and make hardware-table comparisons harder.
- `#define` constants in this file are not register addresses unless explicitly documented by the consuming code. For example, SQ decoder ranges, instruction encodings, and opcodes are immediate constants used inside other register or packet fields.
- Cache and memory operation values (`TC_OP`, `TC_OP_MASKS`, `SH_MEM_*`, TCC selectors) are high risk because a wrong encoding can affect coherency, address interpretation, or cache flush/invalidate behavior.
- Performance selector names are not passive documentation; they are values programmed into performance-monitor select registers. Selecting the wrong event can produce misleading diagnostics without an obvious runtime failure.
- Thread-trace and SQ indirect constants are tied to hardware debug layouts. Incorrect offsets, sizes, or token encodings can corrupt wave debug reads or make trace streams undecodable.

## Unresolved Cross-Chunk References

- The `TCC_PERF_SEL` enum is incomplete in this chunk. Lines 4751-4758 contain `TCC_PERF_SEL_CLIENT121_REQ` through `TCC_PERF_SEL_CLIENT127_REQ` and the closing typedef.
- The next chunk begins additional cache/performance enums, starting with `TCA_PERF_SEL` after `TCC_PERF_SEL` closes.
- The file-level include guard closes after line 4750, outside this requested range.
- Field-level bit placement for most values requires `gfx_8_0_sh_mask.h`; this chunk alone does not reveal which register fields consume each enum.
- Address-level behavior requires `gfx_8_0_d.h` and the relevant C consumers. This chunk contains encodings and selector values, not MMIO offset definitions or access sequencing.
