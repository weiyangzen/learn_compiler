# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h/chunk-f85db4ab3c31-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h/chunk-f85db4ab3c31-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h/chunk-f85db4ab3c31-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h/chunk-f85db4ab3c31-00004-of-00005_research.md` |
| 5 | 1048576-1170133 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h/chunk-f85db4ab3c31-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f85db4ab3c31-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`

**Purpose:** Auto-generated or hardware-derived AMD GFX 8.1 register bitfield header. This chunk defines C preprocessor constants for register field masks and bit shifts, used to pack, unpack, and document 32-bit GPU register values.

**Important symbols/configuration:** The file is guarded by `GFX_8_1_SH_MASK_H`. Macros follow the pattern `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. Visible register families include `CB_*` color buffer/blend/DCC/debug/perf counters, `CP_*` command processor/ring/interrupt/DMA/coherency/queue registers, `CPC_*`, `CPF_*`, `CPG_*`, and `CGTT_*` clock-gating controls. Many repeated indexed blocks exist for color targets `0..7`, rings `0..2`, ME pipes, perf counters, and HQD queues.

**Dependencies:** This header has no visible includes and defines no functions or types. It depends on consumers including it alongside corresponding register address headers and using these masks with MMIO/register write helpers. The constants are pure compile-time ABI/hardware interface data.

**Integration role:** Kernel AMDGPU/DRM code can use these macros to construct register values for GFX 8.1 ASICs. Areas covered in this chunk include render target setup, compression metadata/DCC, command processor rings and doorbells, interrupt enable/status bits, microcode RAM access, queue descriptors, coherency/cache actions, DMA packet state, and debug/stall/busy status decoding.

**Risks:** Values are hardware-contract constants; incorrect masks or shifts can cause register misprogramming, GPU hangs, broken command submission, bad memory addresses, or misleading diagnostics. Several macros expose address alignment assumptions via shifted low address masks such as `ADDR_LO` fields starting at bit 2, 3, 5, or 12. There are visible typo-like hardware names preserved in symbols, such as `SEMAPOHRE`, `ACITVE`, and duplicate `_MASK_MASK` spellings; consumers must use exact macro names. This is only chunk 1 of 5 and ends mid-definition, so the full header contents and closing `#endif` are not visible here.

**Study notes:** Treat this file as a register reference, not logic. Learn it by grouping prefixes: `CB` for color buffer/render backend, `CP` for command processor, `CPC/CPF/CPG` for CP sub-blocks, `HQD/MQD` for compute queue descriptors, and `CGTT` for clock gating. When reading call sites, look for idioms like `(value << FIELD__SHIFT) & FIELD_MASK`, and verify field widths from masks before changing any programming sequence.

### Chunk 2: `chunk-f85db4ab3c31-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`

This chunk is a generated-style AMD GFX 8.1 register bitfield mask/shift header. It exposes C preprocessor constants of the form `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` for packing, unpacking, and documenting GPU register fields. No functions, types, includes, or executable logic are visible in this chunk.

Important symbol groups visible:

- `CP_HQD_*`: compute queue/HQD fields for EOP buffers, context save base/size/control, GDS resource state, and HQD error/status fields.
- `DB_*`: depth buffer/depth-stencil state, render control/override, EQAA, shader depth/stencil exports, HTILE, stencil refs, perf counters, debug registers, watermarks, cache/FIFO sizing, occlusion/zpass counts.
- `GB_*`, `CC_RB_*`, `GC_USER_RB_*`: graphics backend addressing, tile/macro-tile modes, backend maps, render backend redundancy/disable, EDC/RAS-related configuration.
- `GRBM_*`: graphics register bus manager status, soft reset, indexing/broadcast selection, read/write error reporting, trap registers, scratch registers, global/per-SE perf counters.
- `PA_CL_*`, `PA_SU_*`, `PA_SC_*`: primitive assembly clipper/setup/scan-converter state including viewport transforms, clipping/culling controls, scissor rectangles, AA sample locations, raster config, line/stipple state, screen extents, perf counters, debug/trap controls.
- `COMPUTE_*`, `CSPRIV_*`: compute dispatch dimensions/start/restart, program address/resource descriptors, VMID, static CU masks, temp-ring sizing, user SGPR data registers, thread trace metadata, private queue connection fields.
- `RLC_*`, `SMU_RLC_*`, `CGTT_RLC_*`: run-list/controller control, safe mode handshakes, memory sleep, clocks, perf counters, load balancing, microcode/debug access, BIST/ROM controls.

Dependencies are implicit: users need matching register address definitions elsewhere, likely a companion `*_d.h` or similar header. This file only provides bit masks and shifts, so it must be used with register read/write helpers and correct 32-bit integer operations supplied by surrounding DRM/AMDGPU code.

Integration role: this is ABI-adjacent hardware programming data. Driver code can construct register values by shifting field values by `__SHIFT` and masking with `_MASK`, or decode register reads by applying the mask and shift. The constants encode the GFX 8.1 hardware contract and are not policy code.

Risks and cautions:

- The chunk starts and ends mid-file, including a leading fragment `TUS__SHIFT 0x0` and trailing partial `#define RLC_ROM`, so file guards, provenance comments, and adjacent definitions are not visible.
- Several fields include names like `RESERVED`, debug-only fields, clock overrides, soft reset bits, safe mode bits, and trap controls; misuse in live driver paths could hang or reset GPU blocks.
- Masks are raw 32-bit constants. Callers must avoid sign/width mistakes, especially with high-bit masks such as `0x80000000`.
- Repeated indexed register families, such as `GB_TILE_MODE0..31`, viewport/scissor `0..15`, and per-SE perf counters, are easy to mismatch by index.

Study notes: read this file as a hardware register map, not as normal application logic. The naming convention is the main API: `REGISTER__FIELD_MASK` identifies bit positions, and `REGISTER__FIELD__SHIFT` gives the right shift for encoded field values. Cross-reference any use with the companion register-address header and the GPU programming sequence that writes these registers.

### Chunk 3: `chunk-f85db4ab3c31-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`

This chunk is a generated-style AMD GFX 8.1 register bitfield mask/shift header. It contains only C preprocessor constants, with no functions, types, includes, or executable logic visible. The file is meant to support low-level register programming by giving each hardware register field a `*_MASK` and matching `*__SHIFT` value for extracting, setting, and validating packed register bits.

Important symbol groups visible:

- `RLC_*`: Runlist/controller-related fields for ROM control, GPU clock counters, power-gating status/control, GPM thread configuration, VMID/queue IDs, SERDES access, scratch/log registers, SRM commands/status, SMU/CP command exchange, IOV VF state, and RLC/SPM perfmon ring setup.
- `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`: repeated pixel-shader input interpolation/attribute controls. Early entries include `CYL_WRAP` and point-sprite fields; later entries omit some of those fields, which is significant for consumers that assume a uniform layout.
- `SPI_*`: shader processor interpolator, export format, arbiter, debug, trap, resource reservation, context save, perf counter, wave lifetime, shader program address/resource, user-data, and stage-specific state for `PS`, `VS`, `GS`, `ES`, `HS`, and `LS`.
- `CGTS_*` / `CGTT_*`: clock-gating/timing/state-machine controls and per-CU block controls for SP, LDS, SQ, TA/SQC, TD/TCP across CUs 0 through 15.
- `SQ_*` / `SQC_*`: shader queue and scalar cache configuration/cache operation masks near the end of the chunk.

Dependencies are purely preprocessor-level: these macros depend on consumers using the exact register names and bit positions expected by the GFX 8.1 hardware spec. Register address macros are not visible in this chunk, so this file likely supplies bitfield metadata rather than MMIO offsets by itself.

Integration role: driver code can compose register values with expressions like `(value << FIELD__SHIFT) & FIELD_MASK`, and can decode status registers by masking/shifting. Because this is hardware ABI-adjacent data, correctness is more important than style; changes alter how the kernel talks to GPU registers.

Risks and notes:

- The chunk begins and ends mid-file: the first visible line is truncated, and the final macro is cut off at `SQC_DSM_CNTL__SEL_DATA_IC`, so this is not a complete compilable view.
- Many fields are reserved/spare/unused. Callers should preserve or clear these according to hardware rules; blindly writing full register literals is risky.
- Repeated generated patterns make copy/paste or generation errors hard to spot. Examples worth checking against source specs include repeated CU blocks and stage-specific `SPI_SHADER_PGM_RSRC*` layouts.
- Some macro names intentionally contain doubled words such as `TYPE_MASK_MASK`, `QUEUE_MASK_MASK`, or `PG_STATUS_CU_MASK_MASK`; consumers must use exact names.
- Study this as a hardware register map, not normal application code: focus on register family prefixes, mask width, shift position, repeated indexed instances, and which fields are control bits versus status bits.

### Chunk 4: `chunk-f85db4ab3c31-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`

This chunk is a generated-style AMD GFX 8.1 shader/graphics register bitfield header. It contains only C preprocessor constants, almost entirely `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` pairs for extracting or constructing 32-bit hardware register values. No functions, types, includes, or executable logic are visible. The chunk begins mid-definition, so this is a partial view of the file.

Important symbol families visible:

- `SQC_*`, `SQ_*`: shader queue/cache controls, DSM/EDC fields, perf counters, thread trace setup/status/token formats, wave debug/state registers, buffer/image resource descriptor words, sampler descriptor words, and many GCN instruction encoding layouts such as `SQ_SOP2`, `SQ_VOP1`, `SQ_MUBUF_*`, `SQ_MIMG_*`, `SQ_DS_*`, `SQ_FLAT_*`.
- `SX_*`: shader export/blend block debug, clock gating, perf counters, MRT blend optimization, downconvert, epsilon, and per-render-target blend-opt fields.
- `TCC_*`, `TCA_*`, `TCP_*`, `TC_CFG_*`, `TCI_*`: texture/cache hierarchy controls, cache invalidation, address/hash/channel steering, EDC counters, watchpoint registers, load/store/atomic policy tables, volatile controls, and perf counters.
- `TA_*`, `TD_*`: texture address/data controls, status/debug/perf counters, base addresses, credits, and compatibility/packing modes.
- `GDS_*`: global data share configuration, status, protection faults, EDC, debug, direct read/write/atomic registers, GWS resources, VMID base/size windows, OA masks, reset masks, and context switch counters.
- `VGT_*`, `IA_*`, `WD_*`: vertex grouper/tessellator/input assembler/work distributor draw initiation, DMA/index state, primitive/tessellation/streamout/ring sizing, shader stage enablement, clock gating, debug/status, and draw/DMA pipeline internals.

Dependencies are implicit rather than textual: these constants are meant to be consumed by AMDGPU register programming code alongside register offset/address headers and MMIO/packet write helpers. The file itself has no visible dependency on kernel APIs.

Integration role: this is hardware ABI surface. Driver code can use the masks and shifts to set individual fields without hardcoding numeric bit positions. The instruction encoding macros are also binary-tooling relevant because they describe packed GCN instruction word layouts, not just MMIO registers.

Risks and gotchas:

- Constants like `0xffffffff` and high-bit masks should be handled with unsigned 32-bit arithmetic to avoid sign-extension or promotion surprises.
- Many fields are repeated across numbered registers; copy/paste mistakes are easy when selecting `*_SELECT`, `*_SELECT1`, `*_LO`, and `*_HI` variants.
- Names such as `*_MASK_MASK` are intentional for fields named `MASK`, but are easy to misread.
- Reserved/unused fields are defined; writing them casually could violate hardware expectations.
- Address fields are often split into low/high registers or shifted low-address fields, so callers must preserve alignment and width assumptions.

Study notes: read this file as a register map, not as logic. The useful pattern is always “mask then shift.” Group by hardware block prefix first (`SQ`, `SX`, `TCP`, `GDS`, `VGT`) and then by register family. For compiler or binary-analysis study, the `SQ_*` instruction-format macros are the most directly relevant because they expose operand, opcode, and encoding bit positions for GCN instruction words.

### Chunk 5: `chunk-f85db4ab3c31-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`

This chunk is the tail of a C preprocessor hardware register field-mask header for AMD GFX 8.1 graphics/compute ASIC registers. It contains no executable code, types, or functions: only `#define` constants mapping register fields to bit masks and bit shifts.

Important visible symbol families:

- `WD_DEBUG_REG7` through `WD_DEBUG_REG10`: wave/draw or work-distributor debug fields covering FIFO empty/full state, arbitration handshakes, thread-group event/EOP flags, pipe `dr`/`rtr` signals, patch/donut state, and SE output FIFO status.
- `IA_DEBUG_REG0` through `IA_DEBUG_REG9`: input assembler debug fields for busy status, DMA/high-priority DMA request state, FIFO status, pipeline handshakes, draw/index state, primitive grouping, reset matching, event/null/EOP flags, and SE FIFO state.
- `VGT_DEBUG_REG0` through `VGT_DEBUG_REG36`: vertex geometry/tessellation debug fields spanning global busy bits, PI/VR/PT/TE/GS/RCM/TM/CM/GOG/FRMT sub-blocks, FIFO states, shader interface readiness, tessellation patch/ring state, GS/ES/VS table/counter state, primitive/index output state, and PA/SPI interface handshakes.
- `VGT_PERFCOUNTER*`, `IA_PERFCOUNTER*`, `WD_PERFCOUNTER*`: performance counter select, mode, low, and high word masks.
- `DIDT_*`: dynamic power/throttling-related control fields for SQ, DB, TD, TCP, and DBR blocks, including enable/reset bits, min/max power, max power delta, interval sizing, OCP max power, and per-block weight registers.

Dependencies are purely preprocessor-level. Consumers need matching register address definitions elsewhere; this file only supplies field extraction/update constants. The visible file ends with `#endif /* GFX_8_1_SH_MASK_H */`, so it is guarded, though the opening guard is outside this chunk.

Integration role: this header lets driver code decode or compose 32-bit MMIO register values without hard-coded bit arithmetic. The convention is consistent: `REGISTER__FIELD_MASK` selects the field, and `REGISTER__FIELD__SHIFT` gives the right shift for extraction or left shift for insertion.

Risks:

- The chunk begins mid-definition (`0_input_fifo_empty__SHIFT 0x2`), so the first macro name is incomplete in this view.
- These constants must match hardware documentation exactly; a wrong mask or shift silently corrupts register programming or debug interpretation.
- Many field names repeat across registers, so code must always use the full `REGISTER__FIELD_*` macro, not just a field name conceptually.
- Multi-bit fields such as `*_STATE*`, `*_COUNT*`, `PERF_SEL`, `PERF_MODE`, and power limits need range checking by callers before shifting into place.

Study notes: treat this as ABI-like hardware interface data. For reading, use `(reg & MASK) >> SHIFT`; for writing a field, clear with `reg &= ~MASK`, then OR `((value << SHIFT) & MASK)`. The debug-register groups are useful for understanding GPU pipeline backpressure: `busy`, `fifo_empty/full`, `dr`, `rtr`, `rts`, `valid`, `read`, `event`, `null`, and `eop/eopg` fields expose internal pipeline and handshake state.
