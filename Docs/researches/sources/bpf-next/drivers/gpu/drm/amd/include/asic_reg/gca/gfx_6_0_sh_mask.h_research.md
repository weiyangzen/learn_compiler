# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h/chunk-a768a25647d7-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h/chunk-a768a25647d7-00002-of-00003_research.md` |
| 3 | 524288-760436 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h/chunk-a768a25647d7-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a768a25647d7-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h`

This chunk is the start of a generated-style AMD GPU register bitfield header for GFX 6.0 shader/hardware registers. It contains only preprocessor constants: for each register field, a `*_MASK` constant and matching `*__SHIFT` constant encode the bit layout used when packing, unpacking, or modifying MMIO/register values.

Important symbols are organized by GPU block/register family:

- `CB_*`: color buffer/blending state, render target masks, color target base/format/pitch/slice/view fields, CB debug/perf counters, cache/control tuning, shader and target write masks.
- `CC_*` / `GC_USER_*`: shader array and render backend configuration/disable masks.
- `CGTT_*` / `CGTS_*`: clock-gating and power/clock override controls for graphics sub-blocks.
- `CLIPPER_DEBUG_REG*`: clipper pipeline debug FIFO/status/state fields.
- `COMPUTE_*`: compute dispatch dimensions, program addresses/resources, thread counts, user SGPR data registers, VMID, scratch/temp ring sizing, CU enable masks.
- `CP_*`: command processor registers, rings, indirect buffers, DMA commands, coherency controls, interrupts, busy/stall/status registers, microcode RAM access, semaphores, preemption/reset, counters.
- `DB_*`: depth/stencil buffer control, debug, EQAA/MSAA, HTILE/Z/stencil surface layout, render overrides, perf counters, watermarks.
- `GB_*`: graphics backend address/tile configuration and tile mode fields.
- `GDS_*`: global data share atomic/config/debug/status fields.

The naming convention is the core API: `REGISTER__FIELD_MASK` gives the raw bit mask, and `REGISTER__FIELD__SHIFT` gives the right-shift count. Callers typically combine these with helper macros or manual expressions such as `(value << SHIFT) & MASK`, or extract with `(reg & MASK) >> SHIFT`.

There are no functions, types, includes, or runtime dependencies visible in this chunk beyond C preprocessing. Its integration role is ABI/binary-tooling-relevant: these constants define the exact hardware register layout expected by AMDGPU driver code and packet/register programming paths elsewhere. Any mismatch changes how kernel code programs GPU state, dispatches compute, configures render/depth targets, handles CP rings/interrupts, or interprets debug/status registers.

Risks and gotchas:

- The file is hardware-contract data; changing constants is high risk unless regenerated from authoritative register specs.
- Some fields appear duplicated or aliased across related registers, such as base `CP_INT_CNTL` plus ring-specific variants, and `CP_RB*` plus generic `CP_RB_*`.
- Some masks intentionally overlap within debug/control registers, likely reflecting variant meanings or aliases; consumers must use the correct field for the target ASIC/register interpretation.
- Constants use `L` suffixes. Code consuming them should be aware of integer width/sign behavior, especially masks like `0x80000000L` on platforms where `long` width differs.
- This is chunk `00001-of-00003`; the header guard is opened here, but the closing `#endif` and later register definitions are not visible.

Study notes: treat this as a register map, not hand-authored logic. The most useful way to read it is by block prefix, then by register, then by field. For compiler or binary tooling research, this header is useful evidence of how low-level GPU ABI state is represented as C macros before being used to emit MMIO writes, command packets, or debug decoders.

### Chunk 2: `chunk-a768a25647d7-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h`

This chunk is a generated-style AMD GFX 6.0 register field mask header. It defines C preprocessor constants for bit masks and bit shifts, using the repeated pattern `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. The visible content is declarative only: no functions, structs, includes, conditionals, or executable logic appear in this slice.

Important symbol groups visible:

- `GDS_*`: Global Data Share debug, read/write, counters, SEC/DED error counters, GWS resource fields.
- `GRBM_*`: graphics register bus manager status, debug, soft reset, scratch, read-error, performance counter, and per-shader-engine status masks.
- `IA_*`: input assembler debug, DMA state, multi-VGT parameters, VMID override, and IA performance counter fields.
- `PA_CL_*`, `PA_SC_*`, `PA_SU_*`: primitive assembler clipper, scan converter, setup/rasterization, scissor, viewport, AA sample locations, polygon offset, point/line control, and performance counter fields.
- `RAS_*`: signature registers and signature enable/mask fields.
- `RLC_*`: run-list controller / graphics power-management fields, clock gating, power gating, load balancing, soft reset, scratch/serdes, counters, and status.
- `SPI_*`: shader processor interpolator/arbitration/debug/performance/shader-program/user-data fields.
- `SQ_*`: beginning of shader queue/resource masks appears at the end, but the chunk cuts off mid-definition at `SQ_BUF_RSRC`.

Dependencies are implicit: consumers need matching register address definitions from companion ASIC register headers, plus kernel/driver register access helpers that apply these masks and shifts. This file itself has no direct dependencies visible in the chunk.

Integration role: these macros are ABI/binary-tooling-relevant because they encode the bit layout expected by the AMD GPU hardware for GFX 6.0 registers. Driver code can compose register values, extract fields from MMIO reads, configure shader program resources, set viewport/scissor/raster state, inspect busy/debug state, program performance counters, and control power/reset behavior without hard-coding bit positions.

Risks and gotchas:

- The chunk begins and ends in the middle of the file, so header guards, includes, comments, and adjacent definitions are unavailable.
- Several names contain duplicated `MASK`, e.g. `*_MASK_MASK`; this appears intentional naming from hardware field names, but can be easy to misread.
- Some visible fields overlap within similarly named registers or debug aliases, so consumers must pair masks with the exact register name.
- Values use `L` suffix constants; code should avoid signed-width assumptions when combining high-bit masks like `0x80000000L`.
- Editing by hand is risky: a wrong mask or shift silently corrupts hardware programming.

Study notes: treat this as a hardware register schema, not normal handwritten logic. The useful mental model is `value = (field << SHIFT) & MASK` for writes, and `(reg & MASK) >> SHIFT` for reads. The highest-value areas for compiler/GPU study in this slice are `SPI_SHADER_PGM_RSRC*`, `SPI_SHADER_USER_DATA_*`, `SPI_SHADER_*_FORMAT`, and `SQ_BUF_RSRC*`, since those define shader program resources, user SGPR payload registers, export formats, and buffer resource descriptor fields.

### Chunk 3: `chunk-a768a25647d7-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h`

This chunk is a generated-style AMD GFX6 register bitfield mask header. It contains only preprocessor constants: paired `*_MASK` and `*__SHIFT` macros for packing, unpacking, and documenting hardware register fields. The visible range covers shader/SQ, shader export/SX, texture/cache/TC*, texture address/data units, vertex geometry/tessellation/VGT, and watchdog debug fields, ending with the file’s closing `#endif`.

Important symbol groups include:

- `SQ_*`: shader queue resources, instruction encodings, wave state, debug status, cache invalidation, perf counters, thread trace token formats, image/buffer resource descriptors, and scalar/vector instruction field layouts such as `SQ_SOP*`, `SQ_VOP*`, `SQ_MIMG`, `SQ_MUBUF`, `SQ_MTBUF`.
- `SX_*` / `SXIFCCG_*`: shader export debug, busy state, color/position buffer status, and SX performance counters.
- `TA_*`, `TD_*`, `TCP_*`, `TCA_*`, `TCC_*`, `TCI_*`: texture address/data/cache control, status, performance counters, cache invalidation, address hashing, channel steering, FIFO credits, and EDC counters.
- `VGT_*`: vertex geometry/tessellation registers, DMA index fetch fields, draw initiator fields, shader stage enables, streamout configuration, GS/ES/HS/LS/tessellation ring sizing, primitive/index controls, debug registers, status bits, and performance counters.
- `WD_DEBUG_DATA`: a full-width debug data field.

There are no functions, structs, includes, or executable logic visible in this chunk. Dependencies are implicit: C/C++ driver code can include this header and combine these macros with register addresses from companion ASIC register headers. Typical usage would be read-modify-write operations like masking a field, shifting a value into position, or decoding a hardware register dump.

Integration role: this file acts as ABI-like documentation between the AMDGPU driver and GFX6 hardware. The macro names encode the register and field names, while the numeric constants define exact wire-level bit positions. Compiler-related study value comes from seeing how hardware instruction encodings and register layouts are represented as preprocessor symbols rather than typed abstractions.

Risks and caveats:

- The chunk starts mid-definition (`_WORD1__SWIZZLE_ENABLE__SHIFT`), so earlier context and header guards are not visible.
- Constants use `L` suffixes; callers should be careful with signedness and width when shifting or composing 32-bit register values.
- Some names appear typo-like or generated, e.g. `UNUNSED`, duplicated `MASK_MASK` patterns, and mixed-case debug field names. These should not be “cleaned up” casually because downstream code may depend on exact macro names.
- Reserved/spare/debug fields are hardware-specific and may be unstable or undocumented; writing them incorrectly can affect GPU behavior.
- Field masks must be paired with the matching `__SHIFT`; reusing similarly named fields across register blocks is error-prone.
