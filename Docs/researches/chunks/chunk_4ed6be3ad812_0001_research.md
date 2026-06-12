# Chunk Research: chunk_4ed6be3ad812_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 1-2408

## Scope

This chunk is the opening portion of a generated AMDGPU GC 9.1 register bitfield header. It contains the license block, include guard, and preprocessor exports for register field shifts and masks. It has no functions, structs, enums, executable logic, storage definitions, or runtime initialization; its API surface is entirely the set of `#define` constants consumed by C code that reads, writes, packs, or decodes MMIO/indirect GPU registers.

The chunk covers complete definitions for these address blocks before ending in the middle of a register:

- `gc_grbmdec` lines 25-471: GRBM/global graphics register bus manager control, status, reset, traps, error, scratch, and power fields.
- `gc_cpdec` lines 474-1228: command processor CPC/CPF/CP status, stalled/busy diagnostics, firmware header/instruction pointers, queue threshold/availability/read-write pointer fields, and debug interrupt status fields.
- `gc_padec` lines 1234-1914: primitive assembler, VGT, IA, WD, PA/SC, binner, FIFO, UTCL1, shader-array, primitive config, and graphics pipeline control fields.
- `gc_sqdec` starts at line 1917 and is partial through line 2408: SQ/SQC configuration, shader memory config, UTCL1, trap base/mask addresses, DSM/error-injection controls, and the beginning of SQC EDC count fields.

## Exported API Surface

The public surface is a uniform macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for the same field, usually with an `L` suffix.
- Register grouping comments such as `//GRBM_STATUS` and `//SQ_CONFIG` are the only local metadata tying macros to hardware registers.

Important exported families in this range include:

- GRBM status/control macros for idle polling and reset sequencing: `GRBM_STATUS*`, `GRBM_STATUS2`, `GRBM_SOFT_RESET`, `GRBM_GFX_CNTL`, `GRBM_READ_ERROR*`, `GRBM_WRITE_ERROR`, `GRBM_IOV_ERROR`, `GRBM_INT_CNTL`, `GRBM_PWR_CNTL*`, and scratch registers.
- CP/CPC/CPF status and queue macros for command processor diagnostics and queue programming: `CP_CPC_STATUS`, `CP_CPC_BUSY_STAT`, `CP_CPF_STATUS`, `CP_CPF_BUSY_STAT`, `CP_STALLED_STAT*`, `CP_BUSY_STAT`, `CP_STAT`, `CP_ME_CNTL`, `CP_MEC_CNTL`, `CP_RB*_RPTR`, `CP_ROQ*`, `CP_STQ*`, `CP_MEQ*`, `CP_CMD_INDEX`, and `CP_CMD_DATA`.
- PA/VGT/WD/IA macros for front-end and raster pipeline configuration: `VGT_CACHE_INVALIDATION`, `VGT_DMA_CONTROL`, `VGT_SYS_CONFIG`, `VGT_CNTL_STATUS`, `IA_CNTL_STATUS`, `WD_CNTL_STATUS`, `WD_UTCL1_*`, `IA_UTCL1_*`, `PA_CL_ENHANCE`, `PA_SC_BINNER_EVENT_CNTL_*`, `PA_SC_ENHANCE*`, and FIFO/performance controls.
- SQ/SQC macros for shader core and shader cache setup/diagnostics: `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_DSM_CNTL*`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, `SQ_UTCL1_*`, `SQ_SHADER_TBA_*`, `SQ_SHADER_TMA_*`, `SQC_DSM_CNTL*`, and the opening `SQC_EDC_*` definitions.

These macros are expected to be paired with address/offset macros from sibling generated headers, likely files named like `gc_9_1_offset.h` or `gc_9_1_default.h`, and used by AMDGPU register helpers such as read-modify-write code, register dumps, debug paths, GPU reset paths, power management, and VM/cache invalidation flows.

## Control Flow

There is no runtime control flow. The only compile-time control is the include guard:

- line 21 opens `_gc_9_1_SH_MASK_HEADER`;
- line 22 defines it;
- the closing `#endif` is outside this chunk because the source file continues to line 31176.

Downstream control flow is indirect: call sites use these masks and shifts to construct register values, decode hardware status, poll idle bits, enable/disable interrupts, issue resets, or configure queues. For example, a driver path polling graphics-idle state would combine `GRBM_STATUS__GUI_ACTIVE_MASK`, CP busy masks, and per-SE busy masks with values read from matching GRBM registers. A path programming command queues would combine `CP_CMD_INDEX__*`, ROQ/STQ/MEQ thresholds, and read/write pointer masks with register addresses from another header.

## State Model

This header owns no mutable state. It describes hardware state layout:

- Busy/idle state: GRBM, CP, CPC/CPF, VGT, IA, WD, PA, SQ/SQC fields expose whether subblocks are busy, pending, clean, stalled, or waiting on FIFOs/memory.
- Control state: reset, halt, step, invalidate, bypass, clock/power request, queue threshold, FIFO depth, and cache policy fields encode values written to hardware registers.
- Error/diagnostic state: read/write/IOV/RSMU errors, trap registers, UTCL1 fault/retry/PRT status, DSM/error-injection controls, EDC FUE and count fields expose faults or testing hooks.
- Address state: shader trap base/mask low/high fields and memory base/config fields define packed address or VM-related register formats.

The macro values are part of the hardware ABI for GC 9.1. Changing them changes the interpretation of MMIO values globally for every translation unit including this header.

## Dependencies

Direct dependencies are minimal:

- The file depends only on the C preprocessor and include-guard semantics.
- It includes no other headers and introduces no dependency on types or functions.
- Consumers depend on exact spelling and numeric values of the macros.

External semantic dependencies are strong:

- Register addresses are not defined in this chunk; they must come from sibling ASIC register headers.
- Field meanings are defined by AMD GC 9.1 hardware documentation or the generator that produced this header.
- Some fields mirror per-client or per-pipeline concepts used elsewhere in AMDGPU, such as ME/MEC/PFP/CE, GRBM, UTCL1/UTCL2, VMID/VFID, shader arrays, binner events, PA/SC, and SQC EDC.

## Risks

- Because this is generated hardware ABI data, manual edits are high risk. A single wrong mask or shift can corrupt register programming, break idle detection, hide hardware faults, or mis-handle reset/cache invalidation.
- Several fields are control or reset related (`GRBM_SOFT_RESET`, `CP_ME_CNTL`, `CP_MEC_CNTL`, UTCL1 invalidate/force bits). Incorrect use by consumers can wedge GPU blocks or break VM/cache coherency.
- Some mask widths imply multi-bit packed fields; callers must shift values before applying masks or use established AMDGPU helpers. Writing raw unshifted values into a masked field would silently target the wrong bits.
- Many masks use high bits such as `0x80000000L` and full-width `0xFFFFFFFFL`. On platforms where `long` width or signedness assumptions leak into expressions, consumers should use unsigned-safe register helper patterns.
- This chunk ends mid-definition for `SQC_EDC_CNT2`; any per-file synthesis must join the following chunk before claiming complete coverage of SQC EDC counters.

## Unresolved Cross-Chunk References

- The include guard opened at lines 21-22 is not closed in this chunk.
- `gc_sqdec` continues after line 2408. `SQC_EDC_CNT2` is incomplete here: this chunk includes shift definitions only through `SQC_EDC_CNT2__DATA_BANKA_TAG_RAM_SEC_COUNT__SHIFT` at line 2408, while the remaining shifts, all masks, and following `SQC_EDC_CNT3` begin in the next lines.
- Later address blocks visible outside this chunk include additional SQ/SQC instruction decode, thread trace, resource word, UTCL1 cache, SH/SPI, texture, GDS, RB/DB/CB, EA/RMI, VM/UTCL2, RLC, power, hypervisor, CAC, indexed SQ, and DIDT definitions. Whole-file consumers require those later chunks for complete GC 9.1 mask coverage.
- The source path suggests this is only the mask/shift half of a larger generated register set. Offsets, defaults, and possibly enum-style constants are cross-file dependencies not present in this chunk.
