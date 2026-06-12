# Chunk Research: chunk_54738f8b368b_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 1-2418

## Scope

This chunk is the first 2,418 lines of the AMD GC 9.0 shader/register field mask header. It is a generated-style C preprocessor interface, not executable driver logic. The file starts with the AMD/MIT license block, opens `_gc_9_0_SH_MASK_HEADER`, and then exposes register bitfield constants as `#define` macros.

Within this range there are 2,173 `#define` entries. Almost all follow the naming convention:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

The chunk covers the start of the file through the beginning of `SQC_DSM_CNTLB`. It does not include the closing include guard and stops in the middle of that register's field list. The next source lines continue with additional `SQC_DSM_CNTLB` masks and then `SQC_DSM_CNTL2`.

## API Surface

The exported API is a collection of preprocessor macros used by AMDGPU, KFD, powerplay, and related GC 9.0 code to compose, mask, and decode memory-mapped register values.

Major visible groups:

- Header identity at lines 1-22: copyright/license and include guard `_gc_9_0_SH_MASK_HEADER`.
- GCEA error-detection counters at lines 24-80: `GCEA_EDC_CNT` and `GCEA_EDC_CNT2` define two-bit SEC/DED/SED counter fields for DRAM, GMI, page, tag, command, data, and MAM memories.
- `gc_cppdec2` at lines 81-120: CP front-end/back-end EDC count registers such as `CPF_EDC_TAG_CNT`, `CPF_EDC_ROQ_CNT`, `CPG_EDC_TAG_CNT`, `CPG_EDC_DMA_CNT`, `CPC_EDC_SCRATCH_CNT`, `CPC_EDC_UCODE_CNT`, and DC EDC count registers.
- `gc_grbmdec` at lines 124-570: GRBM control, status, soft reset, clock gating, trap, error, interrupt, virtualization, scratch, RSMU, and UTCL2 invalidation field definitions.
- `gc_cpdec` at lines 575-1363: command processor status, busy/stall state, MEC/ME controls, read/write pointer helpers, ROQ/STQ/MEQ/CEQ thresholds and availability, interrupt debug state, and instruction pointer/header dump fields.
- `gc_padec` at lines 1364-2060: graphics front-end and primitive assembly fields for VGT, IA, WD, PA_CL, PA_SC, binner event/performance counters, FIFO sizing, UTCL1 controls/status, shader array configuration, DMA controls, tile steering, and DSM controls.
- `gc_sqdec` at lines 2061-2418: shader queue and scalar instruction/cache fields including `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, wave priority, register credits, FIFO sizing, DSM control, runtime config, shader memory bases/config, shader rate config, interrupt controls, SQ UTCL1 controls/status, trap memory addresses, and the start of SQC DSM registers.

Representative high-density registers in this chunk:

- `CP_CPF_BUSY_STAT`: 62 macros.
- `PA_SC_ENHANCE`: 60 macros.
- `CP_STALLED_STAT2`: 58 macros.
- `CP_CPC_BUSY_STAT`: 56 macros.
- `GRBM_STATUS2`: 50 macros.
- `GRBM_STATUS`: 48 macros.
- `SQ_CONFIG`: 40 macros.
- `SQ_UTCL1_CNTL1`: 34 macros.

This header does not define register addresses. It must be paired with `gc_9_0_offset.h` for `mm*` register offsets and base indices, and often with generated defaults or driver-specific register access helpers.

## Control Flow

There is no C control flow in this chunk: no functions, loops, branches, inline helpers, structs, enums, or variable definitions.

The effective compile-time flow is:

1. A driver source includes this header, usually with GC 9.0 offset/default headers.
2. C preprocessor macro substitution exposes constants for a specific register field's shift and mask.
3. Driver code reads or writes a 32-bit register using an `mm*` address from a companion offset header.
4. The field value is extracted with `value & FIELD_MASK`, shifted by `FIELD__SHIFT`, or inserted by shifting a value and masking it.

Runtime behavior depends on the call sites, not on this file. For example, status polling code can test `GRBM_STATUS__GUI_ACTIVE_MASK`, `GRBM_STATUS2__RLC_BUSY_MASK`, `CP_BUSY_STAT__*`, or `SQ_UTCL1_STATUS__FAULT_DETECTED_MASK`, while initialization code can compose control values for `GRBM_SOFT_RESET`, `CP_ME_CNTL`, `PA_UTCL1_CNTL1`, or `SQ_CONFIG`.

## State

The state represented here is hardware register layout state for GC 9.0, not software-owned mutable state.

Important categories of encoded state:

- Error count state: GCEA, CPF, CPG, CPC, and DC EDC counters distinguish SEC, DED, SED, ROQ, scratch, ucode, tag, command, data, page, and GMI/MAM memory error classes.
- Global graphics state: GRBM status and status-per-SE registers encode command FIFO availability, request pending flags, GUI activity, CP/CPF/CPC/CPG busy bits, RLC/TC/TCC/UTCL2/EA/RMI activity, primitive pipe activity, and GUI cleanliness.
- Reset and clock state: GRBM soft reset, CGTT clock control, GFX clock enable, wait-idle, DSM bypass, power request/response, and RSMU configuration fields.
- Command processor state: CPC/CPF/CP status, busy and stalled-stat registers expose ME/MEC/PFP/CE pipeline activity, ring and indirect-buffer queue state, command queues, ROQ/STQ/MEQ occupancy and thresholds, preemption, halt, and debug/header/instruction-pointer observations.
- Geometry/front-end state: VGT, IA, WD, PA_CL, and PA_SC fields describe FIFO depths, DMA primitive control, cache invalidation, primitive/shader array config, buffer resources, binning event counters, sideband delay, tile steering, and rasterizer/front-end status.
- Address translation/cache state: WD/IA/PA/SQ UTCL1 controls and statuses expose invalidate VMID/all-VMID toggles, retry/fault/PRT detection, FIFO/cache sizing reduction, response/fault behavior, line valid, force miss/snoop/in-order behavior, and page prefetch/fragmentation settings.
- Shader/SQ state: `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_REG_CREDITS`, `SQ_FIFO_SIZES`, shader memory bases/config, shader rate config, interrupt mask/message control, TBA/TMA trap-memory address fields, and DSM error-injection/single-write controls.

Many fields are one-bit flags, while others are packed multi-bit fields. The mask constants are authoritative for width; the shift constants are authoritative for positioning. The `L` suffix on masks makes many constants typed as long integer literals in C expressions.

## Dependencies

Direct dependencies are implicit rather than expressed with `#include` directives in this chunk.

Known local users of this header include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`

Companion generated headers are required for complete register access:

- `gc_9_0_offset.h` supplies `mm*` register offsets and base indices for the same register names.
- `gc_9_0_default.h` supplies default reset/init values for some registers.
- Other ASIC-generation mask headers such as `gc_9_1_sh_mask.h`, `gc_10_1_0_sh_mask.h`, and older `gca/gfx_*_sh_mask.h` provide similar names with generation-specific field placement. Call sites must include the correct ASIC header.

The runtime dependencies are AMD GPU hardware blocks: GRBM, CP/CPC/CPF/CPG/MEC/PFP/CE, VGT, IA, WD, PA_CL/PA_SC, SQ/SQC/LDS, UTCL1/UTCL2, EA/RMI/TC/TCC, RLC, and RSMU.

## Risks

- Hardware contract risk: changing any mask or shift changes how the driver interprets or programs GC 9.0 registers. A one-bit error can cause incorrect reset, idle detection, queue management, VM invalidation, error handling, or shader configuration.
- Cross-generation risk: many macro names also exist in GC 9.1, GC 10.x, and GFX 6/7/8 headers with similar but not always identical bit placement. Reusing a mask from the wrong generation is unsafe.
- Address/mask pairing risk: this file only defines bit fields. Correct use also requires the matching `mm*` register offset from `gc_9_0_offset.h`. Pairing a GC 9.0 mask with a different offset header can silently target the wrong field.
- Multi-bit field risk: fields such as FIFO depths, thresholds, VMID selectors, retry timers, shader rate, resource sizes, and queue availability require shifting and masking. Treating them as boolean flags loses information or writes invalid values.
- Status polling risk: busy/stall/status bits are often used in wait loops. Incorrect interpretation can cause premature completion, hangs, or false timeout reporting.
- Reset/clock risk: `GRBM_SOFT_RESET`, clock-gating, power-control, and DSM bypass fields can affect broad hardware blocks. Accidental writes can disrupt command processing or graphics operation.
- VM/UTCL1 risk: invalidate, fault, retry, force-miss, force-snoop, and page-fragment fields participate in GPUVM behavior. Incorrect programming can create stale translations or fault-handling regressions.
- Generated-file risk: manual edits may be overwritten by register-header regeneration and can diverge from AMD register specifications.
- Chunk-boundary risk: line 2418 ends inside `SQC_DSM_CNTLB`; this chunk alone does not show the complete field set for that register.

## Unresolved Cross-Chunk References

- `SQC_DSM_CNTLB` starts at line 2408 and continues past this chunk. Lines after 2418 include the remaining `SQC_DSM_CNTLB` shift/mask definitions for data hit/miss/dirty/bank fields and then `SQC_DSM_CNTL2`.
- The include guard opened at line 21 is not closed in this range. Later chunks are needed to see the rest of the header and the final `#endif`.
- The chunk begins at the file start, so there is no prior chunk dependency for earlier definitions.
- Complete SQ/SQC DSM error-injection analysis needs the next chunk because `SQC_DSM_CNTL`, `SQC_DSM_CNTLA`, and the partial `SQC_DSM_CNTLB` here are followed by related `SQC_DSM_CNTL2` controls.
- Full GC 9.0 register research also needs companion chunks for later address blocks and companion files such as `gc_9_0_offset.h` and `gc_9_0_default.h`; this chunk alone gives field layout, not register addresses or defaults.
