# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h/chunk-8db8eac7b053-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h/chunk-8db8eac7b053-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h/chunk-8db8eac7b053-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h/chunk-8db8eac7b053-00004-of-00005_research.md` |
| 5 | 1048576-1136970 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h/chunk-8db8eac7b053-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-8db8eac7b053-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`

**Purpose:**  
Generated-style AMD GFX 8.0 register bitfield mask/shift header. This chunk defines C preprocessor constants for extracting or composing fields in GPU registers, especially GFX shader/color/depth/command-processor state. It contains no functions, types, storage, or executable logic.

**Important symbols/configuration:**  
- Header guard: `GFX_8_0_SH_MASK_H`.
- Naming pattern: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- Color buffer/register groups:
  - `CB_BLEND*_CONTROL` for MRT blend state.
  - `CB_COLOR*_BASE`, `PITCH`, `SLICE`, `VIEW`, `INFO`, `ATTRIB`, `DCC_CONTROL`, `CMASK`, `FMASK`, clear words, DCC base.
  - `CB_TARGET_MASK`, `CB_SHADER_MASK`, `CB_HW_CONTROL*`, `CB_DCC_CONFIG`.
- Command processor groups:
  - Ring buffer setup: `CP_RB*_BASE`, `CP_RB*_CNTL`, `CP_RB*_RPTR`, `CP_RB*_WPTR`, doorbell controls.
  - Interrupt enable/status/debug masks for `CP_INT_*`, `CPC_INT_*`, ME1/ME2 pipe interrupts.
  - Microcode/RAM access: `CP_PFP_UCODE_*`, `CP_CE_UCODE_*`, `CP_MEC_ME*_UCODE_*`, `CP_ME_RAM_*`.
  - Queue/dispatch/HQD/MQD state: `CP_HQD_*`, `CP_MQD_*`, `CP_PQ_*`, `CP_HPD_*`.
  - Coherency/cache flush control: `CP_COHER_*`, `COHER_DEST_BASE_*`.
  - DMA, semaphore, append, EOP, streamout, primitive/query counters.
- Depth buffer/register groups:
  - `DB_Z_*`, `DB_STENCIL_*`, `DB_DEPTH_*`, `DB_RENDER_*`, `DB_SHADER_CONTROL`, `DB_HTILE_*`, `DB_PERFCOUNTER*`, `DB_DEBUG*`.
- Many address fields encode alignment in the mask/shift, e.g. `*_ADDR_LO_MASK 0xfffffffc` with shift `0x2`, `*_BASE_LO_MASK 0xfffff000` with shift `0xc`, or `BASE_256B` fields with shift `0x0`.

**Dependencies:**  
This header has no includes and depends only on the C preprocessor. It is intended to be included by AMDGPU driver code alongside corresponding register address headers and helper macros that consume mask/shift constants.

**Integration role:**  
The file is ABI/binary-tooling relevant because these constants describe hardware register layouts. Driver code can use them to program command processor rings, queue descriptors, color/depth render state, performance counters, interrupts, cache/coherency operations, and debug/status polling for GFX 8.0 ASICs.

**Risks:**  
- Incorrect masks or shifts directly produce invalid MMIO/register programming.
- Full-width masks such as `0xffffffff` need unsigned-aware use to avoid sign-extension surprises in typed expressions.
- Several repeated register families differ only by index or engine; copy/paste mistakes are easy when manually editing.
- Some fields are marked `OBSOLETE` or reserved-style names; consumers should avoid assigning semantics beyond the documented field name.
- The provided chunk ends mid-definition at `DB_DEBUG3__SLOW_PREZ_TO_A2M_OMASK_RAT`, so this is only a partial view of the header.

**Study notes:**  
Treat this file as a hardware layout map, not as driver policy. Read it together with code that writes registers to understand which masks are active in real paths. The most useful pattern is pairing a value with `FIELD__SHIFT` and `FIELD_MASK`, then OR-ing multiple fields into a 32-bit register value. For compiler or binary-tooling study, this is a compact example of generated hardware interface metadata encoded as C macros.

### Chunk 2: `chunk-8db8eac7b053-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`

This chunk is a generated-style AMD GFX 8.0 register bitfield mask header. It contains only C preprocessor constants, mostly paired as `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, used to encode/decode 32-bit GPU MMIO/register values. The chunk is partial: it begins mid-definition and ends mid-symbol at `RLC_SPM_IA`, so surrounding include guards, comments, register addresses, and helper macros are not visible.

Important visible register families include:

- `DB_*`: depth buffer debug, cacheline, FIFO, watermarks, occlusion/z-pass counters, and clock-gating fields.
- `CC_*`, `GC_USER_*`, `GB_*`: render backend redundancy/disable, address config, tile mode, macrotile mode, backend map, EDC/RAS-related fields.
- `GRBM_*`: graphics register bus manager status, soft reset, indexing, debug, traps, read/write error capture, and perf counters.
- `PA_CL_*`, `PA_SU_*`, `PA_SC_*`: primitive assembly clipper, setup, scan converter, viewport/scissor, MSAA sample locations, raster config, polygon offset, line/stipple, and perf counters.
- `COMPUTE_*`, `CSPRIV_*`: compute dispatch dimensions, shader program resource registers, VMID/resource limits, user data SGPR payloads, wave restore, thread trace, and privileged compute queue connection fields.
- `RLC_*`: run-list/controller control, safe mode, microcode access, GPM/SPM/SRM debug, power gating, clock gating, CU masks, SERDES access, SMU/CP command/response, and perf-monitor ring configuration.

Dependencies are minimal and implicit: this header requires only the C preprocessor. It exposes constants consumed by other driver code that reads or writes AMD GPU registers. No functions, structs, enums, includes, or runtime logic are visible in this chunk.

Integration role: these constants form a hardware ABI layer between the DRM AMDGPU driver and GFX 8.0 ASIC registers. Driver code can combine a field value with `SHIFT`, mask it with `MASK`, and write the result to the matching register address defined elsewhere. Binary tooling, register dumps, tracing, and diagnostics can also use these names to decode raw register values into hardware fields.

Risks and sharp edges:

- The values are hardware-contract data; a wrong mask or shift silently programs the wrong bits.
- Many fields are reserved or debug-only, so writing them without the corresponding hardware spec can destabilize the GPU.
- The repeated indexed blocks, such as `GB_TILE_MODE0..31`, viewport/scissor `0..15`, and per-SE counters, are easy to misuse with off-by-one register selection.
- Several names contain doubled suffixes like `*_MASK_MASK`, which appears intentional in generated naming but is awkward for tooling/search.
- Full-width fields use `0xffffffff`; callers must preserve intended 32-bit unsigned behavior.
- This chunk alone does not show register addresses, access permissions, reset defaults, or whether fields are read-only/write-only.

Study notes: read the macro name as `block/register__field__attribute`. For example, `COMPUTE_PGM_RSRC1__VGPRS_MASK` and `COMPUTE_PGM_RSRC1__VGPRS__SHIFT` define the bit slice for the `VGPRS` field inside `COMPUTE_PGM_RSRC1`. The file is best studied alongside the matching register-address header and the AMDGPU code that programs GFX 8.0 initialization, compute dispatch, power management, and perf counter paths.

### Chunk 3: `chunk-8db8eac7b053-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`

This chunk is a generated-style C preprocessor register-field map for AMD GFX 8.0 graphics core registers. It defines `_MASK` and `__SHIFT` constants for packed 32-bit hardware register fields, with no functions, types, includes, or executable logic visible in this slice.

Important symbol groups visible here:

- `RLC_SPM_*`: streaming performance monitor sample delays, mux select address/data, ring read pointer, and segment threshold fields.
- `RLC_GPU_IOV_*`: GPU virtualization fields for VF enablement, command execution/status, function IDs, per-VF time quanta, active function ID, microcode/scratch access, SDMA save/restore state, reset requests, interrupt force/disable, and scheduler data.
- `SPI_PS_INPUT_CNTL_0..31`: pixel shader input attribute controls, including offsets, default values, flat shade, cylindrical wrap, point sprite texture flags, duplicate flags, FP16 interpolation, and attribute-valid bits. Later entries omit some fields present in earlier entries, so consumers must use the exact macro set per register.
- `SPI_*`: shader processor interpolation, input enable/address masks, barycentric controls, export formats, arbiter priority/cycles, debug/trap controls, resource reserve controls per CU, context save, shader stage program resources, user data registers, perf counters, debug busy flags, clock gating, wave lifetime limits/status, GDS credits, export buffer sizing, and trap-screen/program address fields.
- `CGTS_*` / `CGTT_*`: clock-gating / clock-throttling control fields, including per-CU blocks and per-unit override/hysteresis controls.
- `SQ_*` / `SQC_*`: shader queue and scalar cache configuration, cache invalidate/writeback controls, DSM controls, random wave priority, register credits, FIFO sizes, shader-rate controls, interrupts, perf counters, bank disable masks, power throttle, timestamps, and thread trace setup.

Dependencies are only the C preprocessor and code that knows the matching register addresses. This file supplies bit layouts, not access helpers; callers must combine these constants with register address definitions and MMIO/register write helpers elsewhere.

Integration role: this header is ABI/binary-tooling-relevant because it encodes hardware-visible bit positions for GPU register programming. Driver code can use these macros to construct register values, extract fields from register reads, configure shader stages, virtualization state, performance counters, clock gating, cache behavior, and debug/thread-trace machinery.

Risks and cautions:

- The chunk begins and ends mid-file, so surrounding include guards, comments, address definitions, and trailing thread-trace fields are not visible.
- Reserved fields are explicitly defined in many registers; code should avoid writing nonzero reserved bits unless hardware documentation requires it.
- Repeated generated names like `TYPE_MASK_MASK`, `QUEUE_MASK_MASK`, `SQC_BANK_MASK_MASK`, and `VM_ID_MASK_MASK` are intentional-looking macro names from field names containing `MASK`; avoid “cleaning” them by hand without checking all uses.
- Many fields are full-width `0xffffffff`, where shifting is zero and masking is still important for consistent generated code paths.
- Similar shader-stage registers are not identical: PS, VS, GS, ES, HS, and LS resource masks differ in fields such as `VGPR_COMP_CNT`, `CU_GROUP_ENABLE`, `LDS_SIZE`, `EXCP_EN`, and stream-output bits.

Study notes: read the names as `REGISTER__FIELD_MASK` plus `REGISTER__FIELD__SHIFT`. For write construction, mask the shifted value into the target field; for reads, mask then shift down. The major conceptual clusters in this chunk are RLC virtualization/perf monitoring, SPI shader frontend/program setup, CGTS/CGTT clock controls, and SQ/SQC execution/cache/performance/debug controls.

### Chunk 4: `chunk-8db8eac7b053-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`

This chunk is a partial view of a generated-style AMD GFX 8.0 register bitfield mask header. It contains only preprocessor `#define` constants mapping hardware register fields to `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` values. The visible slice starts mid-definition (`HIFT 0xe`) and ends mid-line, so file boundaries, include guards, comments, and generator metadata are not visible.

Important symbol groups include:

- `SQ_*`: shader queue/thread tracing, wave state, instruction encodings, resource descriptors, scratch/GPR allocation, EDC counters, debug/status, interrupts, and shader instruction format fields such as `SQ_SOP2`, `SQ_VOP1`, `SQ_MUBUF_*`, `SQ_MIMG_*`, `SQ_DS_*`, `SQ_FLAT_*`.
- `SX_*`: shader export debug/busy state, clock-gating control, and performance counter selection/data fields.
- `TCC`, `TCA`, `TCP`, `TCI`, `TC_CFG_*`: texture/cache controller fields, cache policy tables, invalidation controls, watchpoints, address hashing, EDC counters, clock controls, and perf counters.
- `TA`, `TD`: texture address/data control, status, debug, perf counters, scratch, and clock-gating fields.
- `GDS_*`: global data share configuration, VMID partitioning, GWS/OA resources, atomics, protection faults, debug registers, EDC, context-switch counters, perf counters, and reset controls.
- `VGT`, `IA`, `WD`: vertex/geometry/tessellation/input assembler/work distributor draw setup, DMA/index state, shader-stage enables, streamout, tessellation parameters, GS rings, debug/status, and clock-gating fields.

There is no executable logic, types, functions, or direct includes in the visible chunk. The dependency pattern is purely textual: C code including this header can use these constants when composing or decoding MMIO register values, packet payloads, shader resource descriptors, perf counter programming, debug dumps, and hardware command fields. The paired mask/shift convention supports common register helpers such as `(value & FIELD_MASK) >> FIELD_SHIFT` or `(field << FIELD_SHIFT) & FIELD_MASK`.

Integration role: this header is ABI/binary-tooling-relevant because the constants encode hardware-visible bit layouts for GFX 8.0. Downstream driver code, diagnostics, tracing, perf tooling, or command submission setup may depend on exact numeric values. The visible instruction encoding masks are especially relevant to disassembly/trace decoding and packet/register interpretation.

Risks:

- Any incorrect mask or shift silently programs or decodes the wrong hardware bits.
- Many fields are full-width `0xffffffff`; callers must use appropriately sized unsigned types to avoid signed overflow or promotion surprises.
- Repeated register families use similar names with small differences, e.g. `*_SELECT`, `*_SELECT1`, `PERF_SEL`, `PERFCOUNTER_SELECT`, and `*_MASK_MASK`; manual edits are error-prone.
- Reserved/unused/spare fields are defined, but writing them may still be unsafe unless the consuming code knows the required hardware behavior.
- This chunk is truncated at both ends, so file-level guards and adjacent definitions cannot be verified from the prompt.

Study notes: treat this as generated hardware specification data, not hand-authored business logic. When using it, identify the register block first (`SQ`, `TCP`, `GDS`, `VGT`, etc.), then the exact register and field. Cross-check paired `_MASK` and `__SHIFT` values before encoding writes, especially for multiword structures like SQ buffer/image resources, thread trace tokens, GDS VMID/GWS resources, and VGT streamout or tessellation configuration.

### Chunk 5: `chunk-8db8eac7b053-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`

This chunk is a generated-style AMD GFX 8.0 shader/register bitfield mask header. It defines C preprocessor constants for 32-bit register field masks and bit shifts, using the naming pattern `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. The visible section is entirely macro data, with no functions, structs, includes, or executable logic.

Important symbol groups:

- `VGT_DEBUG_REG2` through `VGT_DEBUG_REG36`: debug/status bitfields for the VGT pipeline, including hull/local shader activity, FIFO empty/full states, ready-to-receive/read handshakes, geometry shader state, tessellation ring/patch state, stream/output primitive handling, and PA/SPI interface status.
- `VGT_PERFCOUNTER*`, `IA_PERFCOUNTER*`, `WD_PERFCOUNTER*`: performance counter select and counter value fields. Select registers expose `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `CNTR_MODE`, and `PERF_MODE*`; counter readback registers expose full-width `PERFCOUNTER_LO` and `PERFCOUNTER_HI`.
- `DIDT_*`: Dynamic Inductive Droop/Thermal-style control fields for several GPU blocks: `SQ`, `DB`, `TD`, `TCP`, and `DBR`. These include enable/reset/ref-clock bits, min/max power fields, power delta/interval configuration, OCP max power, per-event weights, stall control, tuning control, and maximum stalls allowed fields.
- Full-width indirect/data fields appear as `DIDT_IND_INDEX__DIDT_IND_INDEX_MASK` and `DIDT_IND_DATA__DIDT_IND_DATA_MASK`.

Dependencies are implicit: consumers must include this header alongside the corresponding register-address header for GFX 8.0. These macros are useful only when paired with MMIO register reads/writes or helper macros that pack/unpack fields using mask and shift constants.

Integration role: this file is ABI-adjacent hardware interface metadata for the AMD DRM driver. It lets driver code configure or inspect exact hardware register bit layouts without embedding numeric constants inline. Any mismatch between these masks and actual ASIC documentation can cause incorrect GPU programming, broken performance counter setup, bad diagnostics, or power-management instability.

Risks and gotchas:

- The chunk begins mid-token with `rim_valid__SHIFT 0x1e`, so earlier context is missing; do not treat the first visible line as a complete macro.
- Some masks use an `L` suffix while most do not. This can affect type width/sign behavior on unusual build targets or in expressions with shifts, though Linux kernel code generally expects 32-bit register values.
- Field names such as `SPARE`, `UNUSED_*`, and internal pipeline signals are hardware-specific and should not be repurposed without documentation.
- Several fields split logical values into high/low parts, such as `DIDT_STALL_DELAY_HI/LO`, `MAX_POWER_DELTA_HI/LO`, and `DIDT_MAX_STALLS_ALLOWED_HI/LO`; users must combine them according to hardware rules not shown in this chunk.
- Repeated register layouts across `SQ`, `DB`, `TD`, `TCP`, and `DBR` invite copy/paste mistakes if edited manually.

Study notes: read this as a bitfield map, not as driver logic. For any field, extract with `(value & MASK) >> SHIFT` and set with `(field << SHIFT) & MASK`. The most relevant conceptual areas in this chunk are VGT debug pipeline state, performance counter selection/readback, and DIDT power/stall tuning controls.
