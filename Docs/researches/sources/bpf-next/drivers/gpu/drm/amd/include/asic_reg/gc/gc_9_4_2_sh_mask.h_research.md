# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Chunk count: 14

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00001-of-00014_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00002-of-00014_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00003-of-00014_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00004-of-00014_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00005-of-00014_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00006-of-00014_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00007-of-00014_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00008-of-00014_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00009-of-00014_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00010-of-00014_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00011-of-00014_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00012-of-00014_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00013-of-00014_research.md` |
| 14 | 3407872-3509832 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h/chunk-f30c6c8d162d-00014-of-00014_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f30c6c8d162d-00001-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is the beginning of an AMDGPU hardware register bitfield header for the GC 9.4.2 graphics block. It defines C preprocessor constants for register field shifts and masks, guarded by `_gc_9_4_2_SH_MASK_HEADER`. The file contains no executable code, structs, functions, or inline helpers; its role is ABI/hardware-description support for register programming elsewhere in the AMD DRM driver.

Important symbols are the repeated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros. The visible register groups cover several address blocks:

- `didtind`: DIDT/EDC power and throttling controls for SQ, DB, TD, and TCP blocks, including `DIDT_*_CTRL0`, `CTRL1`, `CTRL2`, `CTRL3`, stall pattern registers, MPD scale factors, throttle controls, EDC status, EDC stall delays, overflow counters, rolling power delta, event counters, and PCC perf counters.
- `gc_cpdec`: command processor decode/status registers, including `CP_CPC_STATUS`, `CP_CPC_BUSY_STAT`, `CP_CPF_STATUS`, `CP_BUSY_STAT`, `CP_STAT`, `CP_ME_CNTL`, `CP_MEC_CNTL`, queue/ROQ/STQ/MEQ availability and pointer fields, scratch registers, instruction pointers, and privilege violation status.
- `gc_cppdec`: command processor programming/control registers, including EOP wait timing, UTCL1 controls/errors, ring buffer base/control/read/write pointer registers, interrupt enable/status registers, VMID/priority fields, doorbell ranges, and fatal error controls.

The naming convention is the main integration contract. Driver code can combine these constants with register addresses from companion headers to construct read-modify-write operations, for example by shifting a value by `*_SHIFT` and masking with `*_MASK`. Full-width fields use `0xFFFFFFFFL`; narrow fields encode exact hardware bit positions. The `L` suffix makes these long integer constants, which is typical in generated AMD register headers.

There are no explicit `#include` dependencies in this chunk. Its consumers are expected to include it alongside GC 9.4.2 register offset headers and AMDGPU register access macros. Because this is a hardware-description header, correctness depends on matching the silicon register specification exactly.

Risks and sharp edges:

- Any incorrect mask or shift silently programs the wrong hardware bit, potentially affecting GPU reset, command submission, interrupts, power throttling, or fault handling.
- Many blocks share nearly identical layouts with different prefixes, such as `DIDT_SQ_*`, `DIDT_DB_*`, `DIDT_TD_*`, and `DIDT_TCP_*`; copy/paste or generation errors are easy to miss.
- Some names appear hardware- or generator-derived, including apparent typos like `SEMAPOHRE`; these may be intentional ABI names and should not be “cleaned up” without checking generated-source provenance.
- This chunk ends mid-definition at `CP_INT_STATUS_RING2__GENERIC0_INT_STAT__SHIFT`, so the file is incomplete in the prompt. Do not assume the guard closure or later registers from this partial view.

Study notes: treat this file as a generated register schema, not hand-written logic. Useful review is mechanical: verify each `_MASK` corresponds to its `_SHIFT` and field width, compare repeated block layouts for intended differences, and trace consumers that use CP interrupt, ring buffer, doorbell, and DIDT/EDC macros because those affect core GPU scheduling, fault reporting, and power behavior.

### Chunk 2: `chunk-f30c6c8d162d-00002-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a generated-style AMD GPU register field header for GC 9.4.2. It defines C preprocessor constants for register bit shifts and masks, primarily for command processor, queue scheduling, doorbells, ECC/EDC reporting, HQD/MQD queue state, and GCEA memory/address routing blocks. There are no functions or data structures here; the file is a hardware ABI map consumed by driver code doing MMIO register packing, unpacking, and read/modify/write operations.

Important symbol groups include `CP_*_INT_*` interrupt enable/status masks for ME/MEC/CPC paths, `CP_MEC{1,2}_F32_INTERRUPT` and `_INT_DIS` fault interrupt fields, `CP_PWR_CNTL` and `CP_MEM_SLP_CNTL` power/sleep controls, ECC/EDC first-occurrence and counter fields, `CP_RB_DOORBELL_CONTROL_SCH_*` and `CP_HQD_PQ_DOORBELL_CONTROL` doorbell configuration, `CP_HQD_*` queue descriptor state/control fields, `CP_MQD_*` MQD base/control fields, and `GCEA_*` DRAM/GMI client grouping, virtual-channel, priority, CAM, address normalization, and address decode fields. The `// addressBlock:` comments mark logical register blocks such as `gc_cppdec2`, `gc_cpphqddec`, `gc_didtdec`, and `gc_ea_gceadec`.

Dependencies are implicit: consumers need matching register address definitions from related `asic_reg/gc` headers and typical AMDGPU/kernel helpers that combine masks and shifts. These macros are low-level integration points between driver logic, firmware queue setup, interrupt handling, reset paths, and GPU memory-routing configuration.

Risks are mostly correctness and maintenance risks. A one-bit error can misprogram hardware, mis-handle interrupts, or corrupt queue setup. Several fields use high-bit masks such as `0x80000000L`; callers should treat values as unsigned 32-bit register fields. Reserved fields appear in masks, so driver writes must preserve unknown/reserved bits unless hardware documentation says otherwise. The chunk also contains repeated definitions for `CP_ME1_INT_STAT_DEBUG__PRIV_REG_INT_ASSERTED` and `CP_ME2_INT_STAT_DEBUG__PRIV_REG_INT_ASSERTED`, suggesting generated duplication that could be harmless but should not be hand-edited casually.

Study notes: read symbols by register prefix first, then field suffix. `_SHIFT` gives the field lsb, `_MASK` gives the already-positioned bitmask. Address-like fields often start at bit 2, 3, or 12, implying alignment requirements. Doorbell and queue-control fields are central to CP/HQD scheduling behavior; ECC/EDC and UTCL1 status fields are central to fault diagnosis.

### Chunk 3: `chunk-f30c6c8d162d-00003-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a partial view of an AMD GPU register bitfield mask header for GC 9.4.2. It contains only C preprocessor constants: `__SHIFT` and `_MASK` definitions used to encode/decode hardware register fields. No functions, structs, includes, or control flow are visible.

Purpose: define the hardware-visible bit layout for several GC address blocks. The chunk starts mid-register around `GCEA_ADDRDEC_MISC_CFG`, then covers GCEA address decode, normalization, IO arbitration/priority, performance counters, EDC/DSM error injection, clock gating, CAC/DIDT/EDC throttling, GDS status/protection/EDC, and GDS per-VMID aperture registers.

Important symbol groups:
- `GCEA_ADDRDEC*`: chip-select enable/base/mask/config/select fields for DRAM/GMI address decoding across instances `0`, `1`, and `2`, including secondary chip selects.
- `GCEA_IO_*`: read/write client-to-group maps, combine flush timers, group burst limits, priority aging/queue/fixed/urgency controls, urgency masks, and quantization thresholds.
- `GCEA_PERFCOUNTER*`: low/high counter values, counter configuration, and result-control trigger fields.
- `GCEA_EDC*` and `GCEA_DSM*`: error detection/correction counters and DSM/error-injection controls for DRAM, GMI, IO, page memories, tag memories, and MAM memories.
- `GCEA_CGTT_CLK_CTRL`: clock-gating timing and software override/stall override fields.
- `GC_CAC*`, `GC_DIDT*`, `GC_EDC*`, `GC_THROTTLE*`, `PCC_*`, `PWRBRK_*`: power, current activity counting, dI/dt, EDC, PCC, and throttling controls/counters.
- `GDS_*`: global data share configuration, busy/status bits, protection fault reporting, VM protection fault reporting, EDC counters, DSM controls, and VMID base/size/GWS/OA aperture fields.

Dependencies are purely preprocessor-level in this visible chunk. The macros are intended to be consumed by lower-level AMDGPU register programming code that writes MMIO registers using matching register address definitions from other headers. The file acts as hardware ABI documentation in source form: each constant encodes a specific bit position or mask that must match the ASIC register specification.

Integration role: this header provides the bitfield vocabulary for driver code, debug tooling, perf/EDC handling, power management, memory-address decoding, and GDS virtualization setup. Because these are raw register layouts, callers are expected to combine masks and shifts when constructing register values or extracting fields from hardware reads.

Risks:
- Any incorrect mask/shift silently programs the wrong hardware bits, which can affect memory routing, arbitration, throttling, fault handling, or error injection.
- The file is highly repetitive; manual edits are error-prone and should be treated as generated/register-spec data unless proven otherwise.
- This chunk begins and ends mid-file, so include guards, generation comments, neighboring register definitions, and complete `GDS_OA_VMID9` onward definitions are not visible.
- Fields ending in high bits, such as `0x80000000L`, depend on consumers using appropriate unsigned/register-width handling.

Study notes: read this as a register map, not algorithmic code. The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, while `REGISTER__FIELD_MASK` gives the already-shifted mask. Repeated register families usually differ only by instance number, chip-select pair, VMID, or read/write direction.

### Chunk 4: `chunk-f30c6c8d162d-00004-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

Partial generated-style AMD GPU register bitfield header for GC 9.4.2. This chunk contains C preprocessor `#define`s for register field shifts and masks, mostly for GDS, DB, PA/SC/CL, CB, CP, VGT, and SPI graphics pipeline registers. It exposes symbolic constants used by driver code to pack, mask, or decode 32-bit hardware register values.

Important visible groups:

- `GDS_*`: global data share and ordered append fields, including per-VMID OA masks, GWS reset registers for resources 0-63, OA reset masks, context-switch status/counters, and enhancement/CGPG restore controls.
- `DB_*`: depth/stencil buffer controls such as render control, depth/stencil view/info, HTILE base, depth bounds, clear values, stencil ops, and compression/decompression override flags.
- `PA_SC_*` / `PA_CL_*`: scan converter, viewport, scissor, clip rectangle, raster config, edge rule, viewport Z min/max, viewport transform scale/offset, and user clip plane data fields.
- `CB_*`: color buffer target/shader masks, blend constants, and DCC control fields.
- `SPI_*`: shader processor input interpolation controls, pixel shader input control entries `SPI_PS_INPUT_CNTL_0` through `31`, PS input enable/address masks, VS export config, barycentric/interpolation control.
- `CP_*`, `VGT_*`: command processor context identifiers and primitive restart index fields.

Dependencies are intentionally minimal: this file only defines macros and has no functions, types, includes, or runtime logic in the visible chunk. Its consumers are expected to combine these constants with register addresses from companion ASIC register headers and with helper macros/functions elsewhere in the AMDGPU driver.

Integration role: these masks form the ABI-adjacent hardware programming contract between the driver and GC 9.4.2 registers. They let code express packet/register programming in named fields instead of raw bit literals, for example enabling `DB_RENDER_CONTROL__DEPTH_CLEAR_ENABLE_MASK` or placing a VMID using `GDS_OA_CGPG_RESTORE__VMID__SHIFT`.

Risks and pitfalls:

- Values are hardware-specific; using them for another GC generation can silently program wrong bits.
- Many repeated register families differ subtly. For example `SPI_PS_INPUT_CNTL_0`-`19` include `CYL_WRAP`/`PT_SPRITE_TEX`, while `20`-`31` omit those visible fields.
- Masks use `L` suffix and 32-bit-looking constants, including high-bit masks like `0x80000000L`; signedness assumptions can matter in C expressions.
- This chunk begins and ends mid-file, so header guards, includes, register address pairings, and trailing fields are not visible.

Study notes: treat this as generated register metadata, not hand-authored logic. The main learning value is mapping graphics pipeline concepts to packed MMIO fields: GDS resource resets, depth/stencil state, scissors/viewports, render target masks, interpolation inputs, and shader export/input wiring.

### Chunk 5: `chunk-f30c6c8d162d-00005-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for the `gc_9_4_2` graphics core. It defines C preprocessor constants for register field shifts and masks, letting driver code compose, extract, and validate MMIO/register packet values without hard-coded bit arithmetic.

Important visible symbol groups:

- `SPI_*`: shader export and temporary ring configuration, including position, Z, color export formats, and temporary ring wave sizing.
- `SX_*` and `CB_BLEND*_CONTROL`: color/blend pipeline controls for MRTs 0-7, blend optimization, downconversion, alpha/color blend factors, blend enable, ROP disable, and related per-target state.
- `DB_*`: depth/stencil, EQAA, shader depth behavior, HTILE/preload, alpha-to-mask, and stencil result compare state.
- `PA_*`: primitive assembly, clipping, viewport transform, rasterization, point/line/stipple state, MSAA sample locations, AA masks, binning, conservative rasterization, and NGG-related raster settings.
- `VGT_*`, `IA_*`, `WD_*`: vertex/geometry/tessellation/streamout/draw control registers, including DMA index setup, primitive IDs, shader stage enables, GS ring sizing, tessellation distribution, streamout buffers, and draw payload controls.
- `CB_COLOR[0-5]_*`: render-target color buffer state for visible MRTs 0-5, including base addresses, base extensions, view slices/mips, format info, attributes, DCC control, CMASK/FMASK/DCC metadata bases, and clear words.

The macro naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset and `REGISTER__FIELD_MASK` gives the pre-shifted mask. Many repeated MRT/color-buffer blocks use identical layouts per target, which is important for table-driven setup code elsewhere.

Dependencies are implicit: this header has no functions, types, includes, or executable logic in the visible chunk. It depends on C preprocessor use by AMD DRM driver code and on matching register address definitions from companion ASIC headers. The `L` suffix on constants makes masks long integer literals; users should still cast or use helpers carefully when building 32-bit register values.

Integration role: this file is ABI/binary-tooling relevant because these constants encode hardware-facing register layouts. Driver command submission, context state programming, shader pipeline setup, and render target/depth setup code likely include this header to write exact bit patterns expected by GC 9.4.2 hardware.

Risks and study notes:

- Treat values as generated hardware contract data; manual edits are high risk.
- Some field names intentionally contain repeated words, e.g. `RAST_STREAM_MASK_MASK`, because the field itself is named `RAST_STREAM_MASK`.
- The chunk starts mid-file, with a dangling `0x01000000L`, so any preceding macro context is unavailable here.
- Reserved fields such as `VGT_GS_MODE__RESERVED_*` are exposed as masks; setting them without hardware guidance may be unsafe.
- Repeated register families should be compared mechanically if modified, since off-by-one target copies could silently corrupt GPU state.

### Chunk 6: `chunk-f30c6c8d162d-00006-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 9.4.2. It defines `#define` constants for register field shifts and masks, using the consistent pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible range is data-only C preprocessor configuration: no functions, structs, includes, or executable logic.

Important visible register groups:

- Color buffer render target state: `CB_COLOR5_*`, `CB_COLOR6_*`, `CB_COLOR7_*` cover base addresses, view dimensions, format info, DCC compression control, CMASK/FMASK/DCC metadata bases, clear words, swizzle modes, sample counts, resource type, alignment flags, and blend/DCC options.
- Command processor / graphics UDEC block: many `CP_*` definitions cover EOP done addresses/data, fences, stream-out counters, pipe stats, scratch registers, append/atomic/GDS atomic state, DMA controls, coherency ranges/actions, indirect buffer state, completion status, predication, indirect draw/dispatch addresses, index base/type, and sample status.
- Pipeline and shader-visible graphics controls: `VGT_*`, `IA_*`, `PA_SC_*`, `SQ_THREAD_TRACE_*`, `SQC_*`, `SPI_*`, and `DB_*` define primitive/index configuration, tessellation/offchip parameters, thread trace setup/status, cache operations, shader processor configuration, occlusion/Z-pass counters, and screen/trap/stipple state.
- GRBM block: `GRBM_*` exposes global graphics register bus manager status, soft reset, read/write error reporting, power control, trap registers, scratch registers, fence ranges, graphics index/control selection, and per-SE busy/clean status.
- Hypervisor / virtualization / RLC IOV block: `CP_HYP_*`, `RLC_GPU_IOV_*`, `GRBM_*_SR_*`, and `RLC_HYP_SEMAPHORE_*` define microcode address/data ports, virtual function enable/masks/status, scheduler/config registers, interrupt control, doorbell status, SDMA preempt/save/restore status, virtual reset requests, and timer/semaphore controls.
- GDS block: `GDS_*` defines read/write/burst access, atomics, GWS resource tracking, ordered append counters, and OA ring/counter controls.

Dependencies are implicit rather than explicit in this visible chunk. The file provides constants meant to be consumed by AMD GPU driver code that constructs, decodes, or tests MMIO/register values. Address comments such as `// addressBlock: gc_gfxudec`, `gc_grbmdec`, `gc_hypdec`, and `gc_padec` group related hardware blocks, but this chunk does not define register addresses themselves.

Integration role: this header is ABI/binary-tooling-relevant because the masks and shifts encode the hardware register layout. Callers can combine values with shifts and masks to program fields such as cache policy, DMA byte counts, coherency actions, render-target metadata, command processor fences, thread trace capture, GRBM reset/status, and SR-IOV state. A wrong constant here would silently write or interpret the wrong hardware bits.

Risks and sharp edges:

- The chunk begins mid-definition and ends mid-`WD_CNTL_STATUS`, so this is not a complete file view.
- Constants are pure preprocessor macros with no type checking or range validation.
- Many masks occupy high bits, including `0x80000000L`; the `L` suffix may be signed depending on platform width, so users need care when mixing with signed arithmetic.
- Reserved and obsolete fields are still named, for example `OBSOLETE`, `RESERVED`, and `UNUSED`; writing nonzero values to such fields may be hardware-sensitive.
- Several repeated register families differ only by index, such as `CB_COLOR5/6/7` and `RLC_GPU_IOV_SDMA0..7_STATUS`; copy/paste edits would be high risk.
- There is a visible typo-like field name `CP_SAMPLE_STATUS__Z_PASS_ACITVE`, which consumers must use exactly if referencing the macro.

Study notes: read these definitions as a register-layout map, not as driver behavior. For any register, pair `*_SHIFT` with `*_MASK`: mask isolates the bitfield and shift gives its low bit. Address block comments help locate the hardware subsystem. For render targets, focus on `CB_COLORn_INFO`, `ATTRIB`, and `DCC_CONTROL`; for synchronization and memory operations, focus on `CP_*_ADDR_*`, `CP_COHER_*`, and `CP_DMA_*`; for diagnostics, focus on `GRBM_STATUS*`, `GRBM_READ_ERROR*`, `GRBM_WRITE_ERROR`, and `SQ_THREAD_TRACE_STATUS`.

### Chunk 7: `chunk-f30c6c8d162d-00007-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

Partial generated-style AMD GPU register bitfield header for GC 9.4.2. This chunk defines `#define` constants for register field shifts and masks, using the repeated naming convention:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Purpose: provide compile-time constants for encoding, decoding, and updating memory-mapped GPU registers in the AMD DRM driver. The visible section covers graphics front-end, primitive assembly, scan converter, UTCL1/MMU-related controls/status, and extensive performance counter select/data registers.

Important symbol groups:

- `WD_*`, `IA_*`, `VGT_*`: work distributor, input assembler, and geometry/vertex pipeline control/status fields. Examples include `WD_CNTL_STATUS`, `WD_UTCL1_CNTL`, `IA_UTCL1_STATUS`, `VGT_SYS_CONFIG`, `VGT_DMA_CONTROL`.
- `PA_*`: primitive assembler / scan converter fields, including `PA_CL_ENHANCE`, `PA_SC_ENHANCE`, `PA_SC_ENHANCE_1`, `PA_SC_BINNER_*`, FIFO sizing, tile steering, and UTCL1 control fields.
- `*_PERFCOUNTER*_LO/HI`: low/high data register masks for many blocks: `CPG`, `CPC`, `CPF`, `GRBM`, `WD`, `IA`, `VGT`, `PA_SU`, `PA_SC`, `SPI`, `SQ`, `SX`, `GDS`, `TA`, `TD`, `TCP`, `TCC`, `TCA`, `CB`, `DB`, `RLC`, `RMI`.
- `*_PERFCOUNTER*_SELECT`: performance monitor selector/configuration fields, typically including `PERF_SEL`, secondary selector fields, `CNTR_MODE`, `PERF_MODE`, and sometimes `SPM_MODE`.
- `CP_PERFMON_CNTL`: central command processor performance monitor state/control fields.
- `SQ_PERFCOUNTER_CTRL`, `SQ_PERFCOUNTER_MASK`, `SQ_PERFCOUNTER_CTRL2`: shader-stage enable masks, VMID filtering, shader mask selection, and force-enable behavior.

Dependencies are implicit C preprocessor use only; no functions, structs, includes, or runtime code appear in this chunk. These macros are intended to be consumed by register access helpers elsewhere, likely alongside companion address/register-offset headers.

Integration role: this file acts as ABI-adjacent hardware documentation encoded as C macros. Driver code can compose register values with masks/shifts while avoiding handwritten numeric bit positions. Performance tooling paths depend heavily on the `*_PERFCOUNTER*` definitions to program counters consistently across GPU blocks.

Risks:

- Numeric constants are hardware-contract values; any typo silently misprograms registers.
- Many fields are similarly named across blocks but have different selector widths, for example `PERF_SEL_MASK` may be `0xFF`, `0x1FF`, or `0x3FF`.
- Some registers expose reserved/spare/ECO fields; driver code should avoid altering them unless explicitly required by documented sequences.
- Several fields use full-width masks such as `0xFFFFFFFFL`; callers must preserve expected integer width and avoid signedness surprises.
- This is a partial chunk, so include guards, generated-source metadata, companion addresses, and actual use sites are not visible.

Study notes:

- Read masks and shifts as paired definitions; field value extraction is generally `(reg & MASK) >> SHIFT`.
- Performance counter registers come in data registers (`*_LO`, `*_HI`) and selector/control registers (`*_SELECT`, `*_SELECT1`, control/filter registers).
- `addressBlock` comments split the visible content into hardware register regions such as `gc_perfddec` for counter data and `gc_perfsdec` for counter selection/control.
- Repeated macro patterns are intentional; when comparing blocks, verify mask width and shift positions rather than assuming uniform layout.

### Chunk 8: `chunk-f30c6c8d162d-00008-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a generated-style AMD GPU register field mask/shift header for the GC 9.4.2 graphics block. It contains only preprocessor constants: no functions, types, includes, or executable logic are visible. The constants encode bit positions and masks for MMIO register fields used by AMDGPU driver code when composing or decoding hardware register values.

Important visible groups include DB/RMI/RLC performance counter programming, RLC SPM perfmon ring setup, GPU IOV perf counter access, and many clock/power gating controls under `addressBlock: gc_pwrdec`. Naming follows `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, for example `DB_PERFCOUNTER0_SELECT__PERF_SEL_MASK`, `RLC_SPM_PERFMON_CNTL__PERFMON_SAMPLE_INTERVAL_MASK`, and `CGTT_SPI_CLK_CTRL__REG_OVERRIDE_MASK`.

The perfmon section defines fields for counter event selection, counter modes, SPM ring base/size, segment sizes, mux select address/data, read pointers, and sample delay registers for blocks such as `CPG`, `CPC`, `CPF`, `CB`, `DB`, `PA`, `GDS`, `IA`, `SC`, `TCC`, `TCP`, `TA`, `TD`, `VGT`, `SPI`, `SQG`, `SX`, and `RMI`. The masks show a mix of full 32-bit fields, low-byte delay fields, 16-bit high address fields, and packed per-SE/per-core line counts.

The `gc_pwrdec` section defines clock-gating and power-management register fields. `CGTS_*` registers cover shader/compute-unit clock gating state machine controls and per-CU sub-block controls for SP, LDS, SQ, TA, SQC, and TCPI. The repeated `CGTS_CU0` through `CGTS_CU15` pattern indicates per-CU field layouts with common low/high half packing for paired units such as `SP00`/`SP01` or `SP10`/`SP11`.

`CGTT_*_CLK_CTRL` registers expose clock-gating timing and override bits for SPI, PC, BCI, PA, SC, SQG, and SX blocks. Common fields include `ON_DELAY`, `OFF_HYSTERESIS`, soft-stall override bits, clock override bits, and `REG_OVERRIDE`. `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, and `SQ_LDS_CLK_CTRL` expose per-shader-harvest-style `FORCE_CU_ON_SH0/SH1` masks. `SQ_POWER_THROTTLE` and `SQ_POWER_THROTTLE2` define packed fields for min/max power, phase offset, interval sizing, ratio, and reference-clock selection.

Dependencies are implicit: this header is meant to be consumed by AMDGPU C sources together with matching register address headers and helper macros for read-modify-write operations. The constants themselves are ABI/binary-tooling-relevant because incorrect masks or shifts would directly produce invalid MMIO writes.

Main risks are hardware-specific correctness and partial-field writes. Reserved masks are present and should generally be preserved unless the hardware programming guide says otherwise. Many field layouts are repetitive but not perfectly identical: some CU TA/SQC registers omit `SQC` fields, and some `CGTT_SC/SX` registers have missing or shifted reserved regions. Code using these constants should avoid assuming every numbered register has identical fields.

Study notes: read this file as a register schema, not hand-written driver logic. Pair each `*_MASK` with its `*_SHIFT`, verify width from the mask before composing values, and cross-check with the matching address header to understand which MMIO register each field belongs to.

### Chunk 9: `chunk-f30c6c8d162d-00009-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a register-field mask header for AMD GFX IP `gc_9_4_2`. It exposes hardware bitfield metadata as preprocessor macros, not executable logic. The visible content is split by comment-delimited register blocks and follows a strict pattern: each field gets a `__SHIFT` macro and a `__MASK` macro so driver code can pack/unpack MMIO register values deterministically.

Purpose and important symbols:
- Large `CGTT_*`, `*_CGTT_*`, `RMI_CGTT_*`, `GRBM_CGTT_*`, `RLC_CGTT_*` groups describe clock-gating / clock-control registers for many graphics sub-blocks. Common fields are `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, and `SOFT_OVERRIDE*`, plus some block-specific knobs like `MGLS_OVERRIDE`.
- `gc_rbdec` block defines raster/backend/depth/color related control registers:
  - `DB_DEBUG`, `DB_DEBUG2`, `DB_DEBUG3`, `DB_DEBUG4` expose many depth-buffer debug and workaround bits.
  - `DB_CREDIT_LIMIT`, `DB_WATERMARKS`, `DB_SUBTILE_CONTROL`, `DB_FIFO_DEPTH*`, `DB_MEM_ARB_WATERMARKS`, `DB_RMI_CACHE_POLICY`, `DB_DFSM_*` tune backend buffering, cache policy, DFSM flushing, and scheduling thresholds.
  - `GB_ADDR_CONFIG`, `GB_BACKEND_MAP`, `GB_TILE_MODE0..31`, `GB_MACROTILE_MODE0..15` define tiling/addressing layout parameters and are especially ABI-relevant because they encode GPU memory layout assumptions.
  - `CB_HW_CONTROL*`, `CB_HW_MEM_ARBITER_*`, `CB_DCC_CONFIG` configure color-buffer behavior, arbitration, and DCC compression.
- `gc_rlcpdec` block defines run-list controller / power-gating / clock-gating state:
  - `RLC_CNTL`, `RLC_STAT`, `RLC_SAFE_MODE`, `RLC_INT_STAT` are core control/status registers.
  - `RLC_GPM_*`, `RLC_PG_*`, `RLC_DYN_PG_*`, `RLC_AUTO_PG_CTRL` control timers, load balancing, power gating, and per-CU policy.
  - `RLC_SERDES_*` registers describe master masks/busy state for serialized power/control operations.
  - `RLC_CLK_COUNT_*`, `RLC_GPU_CLOCK_*` expose GPU/refclk counters and capture controls.

Dependencies and integration role:
- This header depends on external code to supply register addresses and perform read/modify/write operations; the chunk only provides field encodings.
- It is effectively part of the hardware-software interface for the AMD DRM driver: any code programming GC 9.4.2 registers will use these constants to avoid hardcoding bit positions.
- The `addressBlock:` comments are important study anchors because they group macros by hardware functional area rather than by C abstraction.

Risks:
- This is silicon-specific and low-level; using the wrong mask/shift pair against the wrong ASIC or register offset would silently corrupt hardware programming.
- Many registers contain `RESERVED`/`SPARE` bits. Touching those bits during RMW sequences is risky and should generally be avoided.
- Repetition across `GB_TILE_MODE*`, `GB_MACROTILE_MODE*`, and many `CGTT_*` registers makes copy/paste mistakes easy.
- Debug/workaround registers (`DB_DEBUG*`, `CB_HW_CONTROL_3`) can disable optimizations or change correctness behavior if used outside narrowly intended scenarios.

Study notes:
- Treat each `REG__FIELD__SHIFT` + `REG__FIELD_MASK` pair as a schema for one bitfield; the pattern is more important than any single macro.
- For backend/raster work, focus first on `DB_*`, `GB_*`, and `CB_*` groups.
- For power/clock management, focus first on `CGTT_*`, `RLC_MGCG_CTRL`, `RLC_CGCG_CGLS_CTRL`, and `RLC_PG_*`.
- `GB_ADDR_CONFIG` and `GB_TILE_MODE*` are the most architecture-shaping definitions in this chunk because they govern memory tiling/address layout, not just transient control behavior.

### Chunk 10: `chunk-f30c6c8d162d-00010-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

Partial view of an AMD GC 9.4.2 register bitfield mask header. This chunk contains only preprocessor constants: each hardware register field is represented as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. There are no functions, types, includes, or executable logic visible.

Purpose: provide compile-time bit positions and masks for AMD GPU driver code that programs or decodes GC/MMIO registers. The visible chunk covers several address blocks: RLC control/status, RMI/RMIDEC, shader decoder state, compute dispatch state, and SPI/SX debug/status registers.

Important symbol families:
- `RLC_*`: run-list/controller style fields for SERDES access, GPM scratch/general registers, SPM/SRM memory control, UTCL1 status/error handling, semaphores, clock counters, EDC counters, DSM error-injection controls, and dynamic sleep controls.
- `RMI_*`: request/memory interface controls and status, including `RMI_GENERAL_CNTL`, `RMI_GENERAL_STATUS`, subblock FIFO counters, xbar/arbitration config, UTCL1 control, TCIW formatter controls, scoreboard flush/invalidation state, clock control, and spare registers.
- `SPI_SHADER_*`: shader program register resources for PS/VS/GS/HS/LS/ES, including program base low/high, resource registers, CU enable masks, wave limits, VGPR/SGPR counts, LDS sizing, exception enables, and 32 user-data registers per visible stage/common block.
- `COMPUTE_*`: compute dispatch setup, dimensions, starts/restarts, program address/resource registers, VMID, resource limits, static thread management per SE0-SE7, temporary ring size, relaunch/restore fields, dispatch IDs, checksum, and user data.
- `SX_DEBUG_1`, `SPI_*`: shader/export debug, start phase, DSM/EDC controls, PS CU enable, and wave lifetime limit/status registers.

Configuration pattern: all values are literal hexadecimal constants with `L` suffix. Most registers are 32-bit, with full-width data masks such as `0xFFFFFFFFL`; address high fields are often narrower, e.g. `*_HI__MEM_BASE_MASK 0xFFL` or `*_ADDR_HI__ADDR_MASK 0xFFFFL`. Reserved fields are explicitly represented, which matters for read/modify/write code that must preserve or avoid touching reserved bits.

Dependencies: the chunk itself has no visible dependencies. Its practical dependency is naming agreement with companion register offset headers and driver helper macros that likely combine `*_SHIFT` and `*_MASK` for MMIO packing/unpacking. Those companion files are not visible here, so exact callers cannot be identified from this prompt.

Integration role: this is hardware ABI metadata for the AMD DRM driver. Driver code can use these constants to construct register values for shader setup, compute dispatch, memory translation behavior, error reporting, power/clock gating, and diagnostic/error-injection paths without hardcoding numeric bit positions inline.

Risks:
- A wrong mask or shift silently programs incorrect hardware bits; many fields control VMID invalidation, UTCL1 behavior, dispatch resources, error injection, or clock/power state.
- Reserved masks are visible but do not by themselves enforce safe writes; callers must still preserve reserved bits where required.
- The chunk starts mid-definition and ends mid-`SPI_WF_LIFETIME_STATUS_0`, so file-level guards, generation provenance, complete register coverage, and trailing definitions are not visible.
- Similar repeated register families across stages and SEs make copy/paste or generated-data drift hard to review manually.

Study notes: read this as a generated register map, not hand-authored driver logic. The useful mental model is `value = (field << SHIFT) & MASK`, usually in code that writes MMIO registers or decodes status. Focus on clusters: RLC for controller/internal memory and error controls, RMI for request routing and VM invalidation/scoreboard behavior, SPI shader registers for graphics pipeline program state, and `COMPUTE_*` for compute dispatch ABI.

### Chunk 11: `chunk-f30c6c8d162d-00011-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a generated register-bitfield header for the GC 9.4.2 shader-facing blocks of AMD GPU hardware. It contains only `#define` constants for field `__SHIFT` and `__MASK` values, so its purpose is ABI-stable hardware description rather than logic. The visible areas cover two register blocks explicitly labeled in comments: `gc_spipdec` and `gc_sqdec`, plus preceding SPI status/counter/trap definitions.

Important symbols fall into a few dense families. The SPI side exposes status and tuning registers such as `SPI_WF_LIFETIME_STATUS_[0..20]`, `SPI_LB_*` load-balancing counters, `SPI_CSQ_WF_ACTIVE_*` active-wave telemetry, trap-screen base/limit registers (`SPI_P[0|1]_TRAP_SCREEN_*`), arbitration and pipe-share controls (`SPI_ARB_PRIORITY`, `SPI_ARB_CYCLES_*`, `SPI_WCL_PIPE_PERCENT_*`), debug/trap controls (`SPI_GDBG_*`), CU reservation controls (`SPI_RESOURCE_RESERVE_CU_*`, `SPI_RESOURCE_RESERVE_EN_CU_*`), and compute wave context-save control (`SPI_COMPUTE_WF_CTX_SAVE`). The SQ side defines core shader-processor config (`SQ_CONFIG`, `SQ_CONFIG1`, `SQC_CONFIG`, `LDS_CONFIG`, `SH_MEM_*`, `SH_CAC_CONFIG`, `SQ_UTCL1_CNTL*`), debug/error reporting (`SQ_DEBUG_STS_*`, `SQ_TIMEOUT_*`, `SQ_EDC_*`, `SQC_EDC_*`, `SQ_FED_INTERRUPT_STATUS`), command encodings for instruction formats (`SQ_DS_*`, `SQ_EXP_*`, `SQ_FLAT_*`, `SQ_GLBL_*`, `SQ_MIMG_*`, `SQ_MTBUF_*`, `SQ_MUBUF_*`, `SQ_SMEM_*`, `SQ_SOP*`, `SQ_VOP*`, `SQ_VINTRP`), thread-trace token layouts (`SQ_THREAD_TRACE_WORD_*`), and resource descriptor word layouts (`SQ_BUF_RSRC_WORD*`, `SQ_IMG_RSRC_WORD*`).

Dependencies and integration role are purely structural in this chunk: driver code elsewhere will include this header to pack/unpack MMIO register fields and instruction/resource encodings for GC 9.4.2-specific paths. The naming scheme shows tight coupling to the hardware register database and to companion headers that likely provide register addresses rather than bit masks. The instruction-format macros are especially ABI-relevant because they document exact lane/field placement for shader ISA encodings and descriptor layouts used by command submission, trap handling, thread tracing, and low-level debugging.

Main risks are maintenance and misuse rather than algorithmic bugs. This file is repetitive and version-specific, so copying symbols across ASIC generations or confusing similarly named registers like `SQ_FLAT_*` vs `SQ_GLBL_*`, or `SPI_RESOURCE_RESERVE_CU_*` vs `SPI_RESOURCE_RESERVE_EN_CU_*`, is a realistic failure mode. Many fields are single-bit overrides for debug, clock gating, timeout, error injection, or trap behavior; writing the wrong mask could silently change hardware behavior. Study notes: treat this as a reference map, not hand-authored logic; read families together by prefix; and when analyzing call sites, track whether code uses raw masks directly or helper macros to shift values into place, because the correctness boundary here is exact bit placement.

### Chunk 12: `chunk-f30c6c8d162d-00012-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 9.4.2 shader/texture/cache/MMU blocks. It contains only `#define` constants for register field shifts and masks; there are no functions, types, includes, or executable logic visible.

Important symbol groups visible:

- `SQ_IMG_RSRC_WORD[2-7]` and `SQ_IMG_SAMP_WORD[0-3]`: image resource and sampler descriptor fields such as dimensions, mip levels, swizzle/type, array/meta fields, LOD, filtering, border color, compression, and coordinate behavior.
- `SQC_*_UTCL1_*`: instruction/data cache UTCL1 control/status fields for GPUVM defaults, permission/response modes, invalidation, force miss/order, FIFO/cache reduction, EDC disable, VMID perf filters, and fault/retry/PRT detection.
- `TCP_*`, `TCI_*`, `TCC_*`, `TCA_*`, `TCX_*`: texture/cache pipeline controls, status, channel steering, cache policy, volatile policy, clock-gating controls, EDC counters, DSM/error-injection controls, soft reset, writeback/invalidate status, and perf counter filters.
- `TCP_WATCH[0-3]_*`: watchpoint address/control fields including address high/low, mask, VMID, ATC, mode, and valid bit.
- `TD_*` and `TA_*`: texture data/address block status, credits, feature controls, determinism-related controls, scratch registers, DSM/error injection, and EDC counters.
- `ATC_L2_*`, `L2TLB_*`, `UTC_GPUVA_*`, `VM_L2_*`: address translation/L2 TLB/VM L2 control, cache data, perf counters, translation assist request/response, cache invalidation, protection fault controls/status, dummy fault address, identity aperture, and physical offset fields.

Dependencies are implicit: consumers must combine these masks/shifts with matching register address definitions from companion AMD ASIC register headers. The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the already-shifted bit mask. Callers are expected to use kernel register helpers or manual mask/shift operations elsewhere.

Integration role: this file is ABI/binary-tooling relevant because it describes hardware register layouts. Driver code, diagnostics, perf tooling, reset paths, cache/TLB invalidation, VM fault handling, and error-injection/debug paths can depend on these exact constants to program or decode MMIO/register values for GC 9.4.2 hardware.

Risks:

- The chunk begins mid-definition and ends truncated, so file guards, includes, full register coverage, and generation provenance are not visible.
- Constants are raw preprocessor macros with no type safety; incorrect pairing of a mask with a different register field would compile.
- Several masks use high bits such as `0x80000000L` and `0xFFFFFFFFL`; downstream code should avoid signedness assumptions when shifting/comparing.
- Some macro names preserve hardware/spec spelling, including apparent typos like `RETRUN_BUFFER_LEVEL_BUBBLE_THRESHOLD`; these should not be “fixed” casually because external/generated consumers may rely on exact names.
- Many register groups repeat similar layouts, especially perf counters and DSM/error-injection controls; copy/paste edits are high risk.

Study notes: treat this header as hardware schema, not hand-authored business logic. Read it alongside the matching register-offset header and the AMD driver code that uses these macros. For learning, trace one path each for VM fault decode, cache/TLB invalidation, texture sampler/resource setup, and perf counter setup to see how `_SHIFT` and `_MASK` macros become actual register writes or status decodes.

### Chunk 13: `chunk-f30c6c8d162d-00013-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a generated-style AMD GPU ASIC register bitfield header for the GC 9.4.2 block. It contains only C preprocessor constants: `*_SHIFT` bit offsets and `*_MASK` values used to encode/decode hardware register fields. The chunk starts mid-definition and ends mid-definition, so this is a partial view.

Important visible register groups:

- `VM_L2_*`: VM L2 routing/class, reserved client IDs, parity controls, clock-gating controls, busy controls, ECC index/control/status, and EDC configuration.
- `MC_VM_L2_PERFCOUNTER*`: performance counter configuration/result fields, including selector ranges, mode, enable, clear, start/stop triggers, saturation behavior, and low/high counter result fields.
- `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`: repeated per-VMID context control fields for enabling contexts, page table depth/block size, retry behavior, and protection-fault interrupt/default handling for range, dummy page, PDE0, valid/read/write/execute faults.
- `VM_CONTEXTS_DISABLE`: per-context disable bits for contexts 0-15.
- `VM_INVALIDATE_ENG0` through `VM_INVALIDATE_ENG17`: semaphore, request, acknowledge, and address-range field definitions for VM/TLB invalidation engines. Request fields include per-VMID invalidate bits, flush type, L2/L1 invalidation selectors, protection fault status clearing, and request logging.
- `VM_CONTEXT*_PAGE_TABLE_*`: per-context page table base/start/end address low/high fields. Base address fields are full 32-bit halves; logical page start/end high fields expose only low 4 bits in the high register.
- `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`: per-virtual-function framebuffer size/offset fields.
- `MC_VM_MARC_*`: MARC base, relocation, length, enable, and readonly field masks for four regions.
- `VM_PCIE_ATS_CNTL` and `VM_PCIE_ATS_CNTL_VF_*`: PCIe ATS/STU and ATC enable fields, including per-VF ATC enable.
- `MC_SHARED_ACTIVE_FCN_ID`, `MC_VM_XGMI_GPUIOV_ENABLE`, `MC_SHARED_VIRT_RESET_REQ`: virtualization, VF/PF, and XGMI GPU IOV control masks.
- `MC_VM_*_APERTURE`, `MC_VM_*_HBM_*`, `MC_VM_FB_LOCATION_*`, `MC_VM_AGP_*`, `MC_VM_MX_L1_TLB_CNTL`: memory aperture, framebuffer, AGP, local HBM, host mapping, and L1 TLB control fields.
- `GC_CAC_*`: clock/activity counter control, override, weighting, and accumulator field masks for many graphics sub-blocks such as `CB`, `CP`, `DB`, `GDS`, `LDS`, `SPI`, `SQ`, `TCC`, `TCP`, `TD`, and `VGT`.

Dependencies are purely textual: consumers include this header to get symbolic masks/shifts for MMIO register programming. No functions, structs, includes, or runtime logic are visible in this chunk. It likely pairs with separate register-address definitions, but those are not shown here.

Integration role: this is hardware ABI glue for the AMD DRM driver. Driver code can build register values by shifting field values by `__SHIFT` and masking with `__MASK`, or can decode MMIO reads using the same constants. Because these constants describe real hardware bit layouts, they are effectively part of the driver-to-GPU contract.

Risks:

- Any incorrect mask/shift silently programs the wrong hardware bits.
- The repeated per-context, per-engine, and per-VF blocks are easy to mechanically mis-edit; this file should be treated as generated or source-of-truth-derived.
- Some fields occupy high bits such as `0x80000000L`; callers must use unsigned-width-safe operations.
- The chunk begins and ends mid-file, so completeness cannot be verified from this view.

Study notes: learn the naming convention first: `REGISTER__FIELD__SHIFT` gives the low bit, and `REGISTER__FIELD_MASK` gives the positioned bitmask. Repeated blocks usually share identical layout across indices, so compare one representative block before reading all copies. This chunk is most relevant when studying AMDGPU VM setup, TLB invalidation, SR-IOV/VF memory partitioning, ATS/ATC behavior, ECC/error injection, and graphics activity/power counter programming.

### Chunk 14: `chunk-f30c6c8d162d-00014-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

**Purpose:** Partial view of a generated AMD GPU GC 9.4.2 register bitfield mask/shift header. It defines preprocessor constants for extracting or constructing register fields, mostly `__SHIFT` and `_MASK` pairs.

**Important symbols/configuration:**  
This chunk covers many `GC_CAC_*` registers for clock/activity counter weighting, accumulators, and override controls. Accumulator fields are commonly full 32-bit values using `ACCUMULATOR_31_0_MASK 0xFFFFFFFFL`; SQ accumulators split into lower 32 bits and upper `ACCUMULATOR_39_32` masks. Weight registers usually pack two 16-bit signal weights into low/high halves, such as `*_SIG0_MASK 0x0000FFFFL` and `*_SIG1_MASK 0xFFFF0000L`.

It also defines throttle/stall pattern fields for `EDC`, `PCC`, and `PWRBRK`, including packed 15-bit stall patterns, first-pattern tables, hysteresis control, and fixed-pattern performance counters.

The visible `addressBlock` comments introduce `secacind` and `sqind`. `SE_CAC_CNTL`, `SE_CAC_OVR_SEL`, and `SE_CAC_OVR_VAL` describe shader-engine CAC controls. The `SQ_*` section defines shader queue debug, wave state, trap status, hardware IDs, GPR/LDS allocation, instruction-buffer debug, wave PC/instruction snapshots, TTMP registers, execution masks, and interrupt-word layouts.

**Dependencies:**  
No functions, types, includes, or runtime dependencies are visible. This header depends on C preprocessing only. In practice these masks are useful only alongside register address definitions and MMIO access helpers, but those are not shown in the chunk.

**Integration role:**  
This file is ABI/binary-tooling relevant because it encodes hardware register layouts. Driver code can use these constants to read, mask, shift, and write GPU register fields without hard-coding bit positions. Debuggers or register-dump tooling may also use the constants to decode SQ wave state and interrupt words.

**Risks:**  
The chunk starts mid-file, so nearby context such as include guards and earlier register groups is unavailable. The constants use `L` suffixes; consumers should avoid signed-width surprises and prefer unsigned register types when combining masks like `0xFFFFFFFFL` or high-bit masks. Field names such as `OVRRD_*` appear consistently misspelled and should not be “corrected” casually because generated names may be referenced elsewhere. Any edit to these values risks hardware misprogramming or broken register decoding.

**Study notes:**  
Patterns are regular: each register comment is followed by one or more `FIELD__SHIFT` values and matching `FIELD_MASK` values. The mask width often reveals the field size: `0x00000001L` is 1 bit, `0x0000003FL` is 6 bits, `0x000003FFL` is 10 bits, and `0x7FFF0000L` is a packed 15-bit high-half pattern. For SQ wave inspection, key decode groups are `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, `SQ_WAVE_HW_ID`, `SQ_WAVE_GPR_ALLOC`, `SQ_WAVE_IB_STS`, and the `SQ_INTERRUPT_WORD_*` layouts.
