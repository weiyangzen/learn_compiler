# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Chunk count: 13

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h/chunk-4c94f7e877fc-00001-of-00013_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h/chunk-4c94f7e877fc-00002-of-00013_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h/chunk-4c94f7e877fc-00003-of-00013_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h/chunk-4c94f7e877fc-00004-of-00013_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h/chunk-4c94f7e877fc-00005-of-00013_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h/chunk-4c94f7e877fc-00006-of-00013_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h/chunk-4c94f7e877fc-00007-of-00013_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h/chunk-4c94f7e877fc-00008-of-00013_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h/chunk-4c94f7e877fc-00009-of-00013_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h/chunk-4c94f7e877fc-00010-of-00013_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h/chunk-4c94f7e877fc-00011-of-00013_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h/chunk-4c94f7e877fc-00012-of-00013_research.md` |
| 13 | 3145728-3177996 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h/chunk-4c94f7e877fc-00013-of-00013_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4c94f7e877fc-00001-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

Partial AMDGPU GC 9.0 register bitfield header. The visible chunk is entirely preprocessor definitions: for each GPU register field it provides a `__SHIFT` bit offset and a matching `__MASK` constant, used by driver code to compose, extract, and test 32-bit MMIO register values.

Purpose: expose GC 9.0 shader/graphics core register layout for low-level AMD DRM driver code. It does not implement behavior; it is ABI-adjacent hardware description data encoded as C macros.

Important symbol groups visible:
- `GCEA_EDC_CNT*`, `CPF_EDC_*`, `CPG_EDC_*`, `CPC_EDC_*`: EDC/ECC-style SEC/DED/SED count fields for command/data/tag/page memories.
- `GRBM_*`: graphics register bus manager status, power, reset, read/write/IOV error, trap, scratch, and gfx routing fields. Notable masks include `GRBM_STATUS__GUI_ACTIVE_MASK`, `GRBM_SOFT_RESET__SOFT_RESET_*`, and per-SE busy/clean status masks.
- `CP_*`: command processor status, busy, stalled, queue, ring-buffer, micro-engine control, instruction pointer, interrupt-debug, and PRT LOD stats fields. Includes `CP_ME_CNTL`, `CP_MEC_CNTL`, `CP_BUSY_STAT`, `CP_STAT`, `CP_RB*_RPTR`, ROQ/STQ/MEQ availability/stat registers.
- `VGT_*`, `IA_*`, `WD_*`, `PA_*`: primitive assembly / vertex geometry / work distributor / scan converter controls, status, FIFO sizing, cache invalidation, binning events, UTCL1 controls, and pipeline enhancement knobs.
- `SQ_*`, `SQC_*`, `LDS_*`, `SH_MEM_*`: shader queue/cache/LDS/runtime/memory configuration, UTCL1 control/status, shader trap memory base/address fields, DSM/error-injection-related fields. The chunk ends mid-definition in `SQC_DSM_CNTLB`.

Dependencies are minimal and implicit: this header only needs the C preprocessor and a consumer that knows the corresponding register addresses, likely from paired `*_d.h`/offset headers. It defines include guards but no types, functions, structs, or includes.

Integration role: driver code can use these macros with register read/write helpers to isolate fields, for example `(value & GRBM_STATUS__CP_BUSY_MASK)` or `(field << CP_ME_CNTL__ME_HALT__SHIFT) & CP_ME_CNTL__ME_HALT_MASK`. Because names encode register and field, this header is likely generated from AMD register databases and shared across many GC 9.0 ASIC paths.

Risks:
- Constants are hardware-contract values; a wrong mask or shift can cause bad MMIO writes, hangs, incorrect reset behavior, or misleading diagnostics.
- Many fields are control/debug/reset/error-injection related, so accidental use outside the intended sequence is high impact.
- Several masks cover reserved/spare fields; driver code should avoid writing arbitrary values into them unless required by documented workarounds.
- The file is partial here, ending inside `SQC_DSM_CNTLB`, so no conclusion can be drawn about the complete header closure or later register groups.

Study notes:
- Treat suffixes consistently: `__SHIFT` gives the low bit, `__MASK` gives the already-positioned mask.
- Status registers are mostly read/test; control registers such as `GRBM_SOFT_RESET`, `CP_ME_CNTL`, `CP_MEC_CNTL`, `*_UTCL1_CNTL*`, and `PA_SC_ENHANCE*` are write-sensitive.
- Repeated patterns across engines are useful: `*_BUSY`, `*_STALL*`, `*_RPTR/WPTR`, `*_AVAIL`, and `*_CNTL` names indicate diagnostic versus configuration usage.
- Pair this file with the corresponding register-offset header before studying call sites; masks alone do not identify MMIO addresses.

### Chunk 2: `chunk-4c94f7e877fc-00002-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU GC 9.0 register bitfield header. It contains C preprocessor `#define`s for register field shifts and masks, mostly using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible portion is data-only: no functions, structs, includes, or executable logic.

Important symbol groups visible here:

- `SQC_*`: shader queue cache / scalar queue cache fields for DSM controls, EDC/FUE error counters, indirect SQ access, instruction encodings, thread trace token words, buffer/image/sampler resource descriptors, scratch/M0 index words, and UTCL1 instruction/data cache controls/status.
- `SQ_*`: shader core instruction encoding masks for `DS`, `EXP`, `FLAT`, `GLBL`, `MIMG`, `MTBUF`, `MUBUF`, `SMEM`, `SOP*`, `VOP*`, DPP, SDWA, EDC, thread trace, resource descriptor, and scratch formats.
- `SX_*`: `gc_shsdec` block debug/busy and blend/export-related masks.
- `SPI_*`: shader processor interpolator / wavefront lifetime / load-balancer / CU enable / debug / trap screen register fields.
- `TD_*` and `TA_*`: `gc_tpdec` texture data/addressing control, status, DSM/error injection, scratch, and filtering/determinism configuration fields.
- `GDS_*`: `gc_gdsdec` global data share config, busy/status, protection fault, VM protection fault, and EDC counter fields.

Dependencies are implicit C preprocessor usage by AMDGPU register programming code. Consumers are expected to combine these masks and shifts with register read/modify/write helpers from elsewhere. This file does not define register addresses in the visible chunk, only bit positions and masks.

Integration role: this header is ABI/binary-tooling relevant because it documents exact hardware bit layouts for GC 9.0 registers and instruction/resource descriptor encodings. Driver code, debug tools, trace decoders, error handling, and low-level register programming can use these constants to pack fields into 32-bit words or extract fields from hardware status values.

Risks and gotchas:

- The chunk starts mid-symbol (`_SHIFT 0xe`) and ends mid-definition (`#define GDS_EDC`), so this is not a complete view of the file.
- Masks must match shifts exactly; mistakes here would silently corrupt hardware register programming or decode wrong status bits.
- Many fields are adjacent packed 1- to 4-bit counters or selectors, so callers must clear with `_MASK` before setting shifted values.
- Several register families have near-duplicate layouts, such as `SQC_ICACHE_UTCL1_*` vs `SQC_DCACHE_UTCL1_*`, `SQC_DSM_CNTL2A` vs `2B`, and repeated `SPI_WF_LIFETIME_*` registers. Copy/paste edits are high risk.
- Some masks use 16-bit-looking constants such as `0xFFFFL` while most are 32-bit; callers should still treat register values as fixed-width hardware words.

Study notes: read this as a hardware register map, not hand-authored control flow. The most useful mental model is: comments name registers or address blocks, `_SHIFT` gives the starting bit, and `_MASK` gives the occupied bits. For compiler or binary-tooling study, the `SQ_*` instruction encoding groups and `SQ_*_RSRC_WORD*` descriptor layouts are the most relevant visible sections.

### Chunk 3: `chunk-4c94f7e877fc-00003-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 9.0 hardware. It contains only C preprocessor constants: each register field gets a `__SHIFT` and `__MASK` macro used by driver code to pack, unpack, test, and update 32-bit MMIO register values.

Important visible register groups include:

- `GDS_*`: GDS EDC/error injection and diagnostic controls, including single/double error counts, DSM irritator data selection, error injection delay, and watchdog counter fields.
- `DB_*`: depth buffer/debug controls, watermarks, FIFO depths, cache policies, DFSM controls, exception controls, subtile/MSAA layout, and depth/stencil compression/debug override bits.
- `CC_RB_*`, `GC_USER_RB_*`, `GB_*`, `CB_*`: render backend redundancy/disable controls, graphics backend address configuration, tile/macro-tile mode layouts, color buffer hardware controls, cache/tag/FIFO sizing, DCC config, memory arbitration weights, and workaround/debug disable bits.
- `RMI_*`: render memory interface controls/status, xbar arbitration, UTCL1 controls, formatter controls, scoreboard/flush status, clock control, spare bits, and XNACK/fault-related controls.
- `ATC_L2_*`: address translation cache L2 control/status, cache data fields, invalidation behavior, parity status, and clock/power gating controls.
- `VM_L2_*` and `VM_CONTEXT*_CNTL`: virtual memory L2 cache controls, invalidation, protection fault controls/status/address registers, dummy page fault registers, context identity aperture registers, parity/ECC counters, and VM context permission/fault policy fields.

Dependencies are implicit rather than expressed: users of this header must combine these masks with register addresses from sibling AMD ASIC register headers and helper macros/functions elsewhere in the DRM AMDGPU stack. The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; the macros are plain integer constants with `L` suffix and no type safety.

Integration role: this file is ABI-adjacent hardware-description source. It lets C driver code manipulate GC 9.0 MMIO registers without hard-coded bit positions. The visible fields affect GPU memory translation, page fault reporting, render backend topology, color/depth buffer behavior, cache policy, arbitration, clock gating, ECC/parity reporting, and diagnostic/error-injection paths.

Risks and sharp edges:

- Bitfield mistakes are hardware-critical: wrong masks/shifts can silently program unrelated fields in MMIO registers.
- Several fields are debug, workaround, fault, parity, ECC, or error-injection controls; accidental use can degrade stability or mask real hardware faults.
- Repeated patterned blocks such as `GB_TILE_MODE0` through `GB_TILE_MODE31`, `GB_MACROTILE_MODE0` through `15`, and `VM_CONTEXT0_CNTL` through `4` invite copy/paste assumptions; verify each field width and mask before generalizing.
- Some names contain “UNUSED”, “RESERVED”, “SPARE”, or workaround-style labels. Driver code should avoid assigning meaning beyond the documented mask unless paired with known hardware guidance.
- Full-register masks like `0xFFFFFFFFL` appear for address/data fields; callers must still respect address width and register pairing, especially `LO32`/`HI32` fault and aperture registers.

Study notes: read this as a hardware schema, not executable logic. The most useful way to navigate it is by address block comments: `gc_rbdec` for render/color/depth backend behavior, `gc_rmi_rmidec` for memory interface and xbar/scoreboard state, `gc_utcl2_atcl2dec` for ATC L2 translation cache, and `gc_utcl2_vml2*` for VM L2 and context controls. For code review, check whether call sites use masks with matching register families and whether values are shifted before masking consistently.

### Chunk 4: `chunk-4c94f7e877fc-00004-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 9.0. It defines `#define` constants for register field shifts and masks, with no functions or types. The visible range covers VM context control, VM invalidation engines, memory-controller VM aperture registers, TCP/TCC/TCA cache controls, and the beginning of shader-program resource registers.

Important symbol groups:

- `VM_CONTEXT4_CNTL` through `VM_CONTEXT15_CNTL`: per-VMID context control fields for enabling contexts, page table depth/block size, retry behavior, and protection fault interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute faults.
- `VM_CONTEXTS_DISABLE`: bitmask to disable contexts 0-15.
- `VM_INVALIDATE_ENG{0..17}_SEM`, `_REQ`, `_ACK`, `_ADDR_RANGE_LO32`, `_ADDR_RANGE_HI32`: TLB/cache invalidation engine controls. Request fields include per-VMID invalidation bits, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, and protection fault address clearing. ACK fields mirror per-VMID completion and semaphore status.
- `VM_CONTEXT{0..15}_PAGE_TABLE_BASE_ADDR_{LO32,HI32}`: full-width low/high page directory entry fields.
- `VM_CONTEXT{0..15}_PAGE_TABLE_START_ADDR_*` and `_END_ADDR_*`: logical page-number bounds, with low 32-bit fields and high 4-bit fields.
- `MC_VM_*`: VM aperture/framebuffer/AGP/MMIO/top-of-DRAM/cacheable/local-HBM address controls, including `MC_SHARED_VIRT_RESET_REQ` for VF/PF reset request bits.
- `TCP_*`, `TC_CFG_*`, `TCI_*`, `TCC_*`, `TCA_*`: texture/cache pipeline control, status, invalidation, steering, address hashing, cache policy, EDC counters, error-injection/DSM controls, writeback invalidate, soft reset, and burst control.
- `SPI_SHADER_*_PS` and `SPI_SHADER_*_VS`: shader program resource, program address, and user data field masks for pixel and vertex shader stages. The chunk ends mid-definition at `SPI_SHADER_PGM_RSRC2_VS__SO_BASE3_EN_MASK`.

Dependencies are purely preprocessor-level. Consumers must combine these masks/shifts with register address definitions from companion headers and register read/write helpers elsewhere. The `L` suffix makes constants long integer literals, which matters for C preprocessor arithmetic but still represents 32-bit register fields here.

Integration role: this header is ABI/binary-tooling relevant because these constants encode hardware register layouts. Driver code, debug tooling, command submission setup, VM programming, cache invalidation, and shader register programming depend on exact bit positions.

Risks:

- Off-by-one or copied mask errors would directly program incorrect hardware bits.
- Many repeated per-context/per-engine blocks invite mechanical duplication mistakes; changes should be generated or diffed against authoritative register specs.
- Some masks use full-width values like `0xFFFFFFFFL`; care is needed with signedness and 32/64-bit host assumptions.
- The visible chunk is partial, so include guards, license, register addresses, and later shader fields are not visible here.

Study notes: read this as a hardware register map, not algorithmic code. The main pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; values are intended for extracting or composing fields with shifts and masks. The VM invalidation and page table context blocks are the most relevant to memory-management behavior, while the TCP/TCC/TCA blocks describe cache control and diagnostics.

### Chunk 5: `chunk-4c94f7e877fc-00005-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

Partial view of a generated AMD GC 9.0 register bitfield mask header. This chunk contains only preprocessor definitions: each hardware register field is represented by paired `__SHIFT` and `_MASK` macros for composing, extracting, or testing 32-bit register values.

Important symbol groups visible:

- Shader program/user-data registers for graphics stages: `SPI_SHADER_USER_DATA_VS_0..31`, `SPI_SHADER_PGM_RSRC*_GS`, `SPI_SHADER_USER_DATA_ES_0..31`, `SPI_SHADER_PGM_RSRC*_HS`, `SPI_SHADER_USER_DATA_LS_0..31`, and `SPI_SHADER_USER_DATA_COMMON_0..31`.
- Compute dispatch/programming registers: `COMPUTE_DISPATCH_INITIATOR`, dimensions/start/restart registers, thread counts, program address registers, `COMPUTE_PGM_RSRC1/2`, `COMPUTE_RESOURCE_LIMITS`, static CU/thread management, VMID, trap/restore/relaunch, and `COMPUTE_USER_DATA_0..15`.
- Command processor blocks under visible comments `addressBlock: gc_cppdec` and `gc_cppdec2`: `CP_DFY_*`, ring buffer base/control/read/write pointer registers, doorbell controls/ranges, VMID/preempt/status, interrupt control/status for rings and ME/MEC pipes, UTCL1 control/status/error registers, ECC/error/debug registers, microcode program-counter/interrupt-routine start registers, and scheduler doorbell controls.
- Many data/address fields are full-width pass-throughs with `__SHIFT 0x0` and `_MASK 0xFFFFFFFFL`; high address halves are often limited to `0xFFL` or `0x0000FFFFL`.

Dependencies are implicit C preprocessor usage only. This header does not define functions, types, includes, or storage. It is intended to be included by AMDGPU driver code that writes MMIO/packet/register values using these masks and shifts, likely alongside companion address headers that define register offsets.

Integration role: this file is ABI/binary-tooling relevant because the numeric bit positions encode the hardware programming interface for GC 9.0 GPUs. Callers depend on these constants to configure shader resources, compute dispatch state, command processor queues, doorbells, interrupts, error handling, VMID/preemption, cache/UTCL1 behavior, and ring buffers.

Risks and gotchas:

- A wrong mask or shift silently programs the wrong hardware bit; review changes against authoritative register specs or generated source data.
- Several similarly named registers differ subtly, e.g. `CP_INT_STATUS_RING0` uses `GCNTX_BUSY_INT_STAT` while nearby ring status macros use `CNTX_BUSY_INT_STAT`.
- Repeated families such as `CP_ME1_PIPE*_INT_*` and `CP_ME2_PIPE*_INT_*` invite copy/paste mistakes.
- Address fields with nonzero shifts, such as doorbell offsets and ring pointer addresses shifted by `0x2`, imply alignment requirements.
- This chunk starts mid-definition and ends truncated at `#define CP_SD`, so surrounding guard/include context and later field definitions are unavailable here.

Study notes: read macro names as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. To encode a field, shift the value by `__SHIFT` and mask with `_MASK`; to decode, mask then shift down. Group comments mark hardware register blocks and are useful anchors when tracing where driver code configures graphics, compute, and command-processor state.

### Chunk 6: `chunk-4c94f7e877fc-00006-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

Purpose: this chunk is a hardware interface header for AMD GC 9.0 GPU registers. It contributes only preprocessor constants, using the standard `REG__FIELD__SHIFT` and `REG__FIELD_MASK` pattern so driver code can pack/unpack MMIO register fields without hardcoding bit positions.

Important symbols/configuration:
- Command processor and scheduler control: `CP_SD_CNTL`, `CP_SOFT_RESET_CNTL`, `CP_CPC_GFX_CNTL`, then a large `CP_HQD_*` / `CP_MQD_*` family for queue descriptors, doorbells, VMIDs, dequeue/offload, EOP, context save, and error state.
- Shader/pipe/debug control in `gc_spipdec`: `SPI_ARB_*`, `SPI_CDBG_*`, `SPI_GDBG_*`, `SPI_RESOURCE_RESERVE_*`, `SPI_COMPUTE_WF_CTX_SAVE`.
- Power/throttling blocks: `GC_CAC_*`, `GC_DIDT_*`, `GC_EDC_*`, plus indirect access pairs like `*_IND_INDEX` / `*_IND_DATA`.
- Cache/translation/watch blocks in `gc_tcpdec`: `TCP_WATCH[0-3]_*`, `TCP_GATCL1_*`, `TCP_UTCL1_*`, `TCP_PERFCOUNTER_FILTER*`.
- GDS partitioning/reset/context-switch state in `gc_gdspdec`: `GDS_VMID*`, `GDS_GWS_VMID*`, `GDS_OA_VMID*`, `GDS_GWS_RESET*`, `GDS_*CTXSW_*`.
- RAS signature capture in `gc_rasdec`: `RAS_*_SIGNATURE*`, `RAS_SIGNATURE_CONTROL`.
- Depth/stencil and scissor/raster state in `gc_gfxdec0`: `DB_*`, `PA_SC_*`, `PA_SU_*`, `CB_TARGET_MASK`, `TA_BC_BASE_ADDR`, `COHER_DEST_BASE_*`.

Dependencies:
- Intended to be consumed by low-level AMDGPU/DRM code that already knows register addresses; this file only supplies field masks/shifts, not register offsets or access helpers.
- Works with generic bitfield idioms such as `(value << SHIFT) & MASK` and `field = (reg & MASK) >> SHIFT`.

Integration role:
- ABI/binary-tooling relevant because these constants define the software view of GPU register layouts.
- Likely shared across queue management, VM/context switching, debug/trap handling, power management, cache invalidation, RAS diagnostics, and depth/stencil programming paths.

Risks:
- The file is highly repetitive and appears generated; manual edits would be brittle and easy to desynchronize from hardware docs.
- Many fields encode addresses with alignment implied by shifts, for example `*_BASE_ADDR__SHIFT 0x2`, `*_ADDR__SHIFT 0xc`, `TCP_WATCH*_ADDR_L__SHIFT 0x6`; misuse can silently corrupt programmed addresses.
- Several control registers mix enable/status bits in one word, so callers must preserve unrelated bits carefully.
- This chunk begins mid-definition (`_CNTL__SPI_EN__SHIFT`), so it is not a complete view of the surrounding register group.

Study notes:
- Treat each `addressBlock` comment as a functional subsystem boundary.
- The `CP_HQD_*` area is the densest integration surface here: it describes queue memory layout, polling/report addresses, doorbells, scheduling, EOP handling, and context save.
- The `DB_*` and `PA_SC_*` macros are classic graphics pipeline state programming definitions, while `TCP_*` and `GDS_*` are more memory/system-side control surfaces.
- For reverse reading, pair each `*_SHIFT` with its `*_MASK`; the naming is consistent enough to reconstruct field widths quickly.

### Chunk 7: `chunk-4c94f7e877fc-00007-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU GFX9 register bitfield header. It defines preprocessor constants for register field shifts and masks, not executable logic. The visible region covers graphics pipeline state for color buffer output, scissor/viewport state, raster configuration, shader interpolation inputs, blend/depth/stencil control, primitive setup, clipping, point/line state, and early tessellation/output path fields.

Important symbol pattern: every register field is represented as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These constants are intended for composing or decoding 32-bit MMIO/register packet values. Many masks use full-register `0xFFFFFFFFL` for float/data payload registers, while packed control registers expose narrow bit ranges.

Key visible register groups:

- `CB_SHADER_MASK`, `SPI_SHADER_COL_FORMAT`, `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, `CB_BLEND[0-7]_CONTROL`, `CB_COLOR_CONTROL`: color export, MRT format/downconvert, blend optimization, and blend enable/function controls.
- `PA_SC_GENERIC_SCISSOR_*`, `PA_SC_VPORT_SCISSOR_[0-15]_*`, `PA_SC_VPORT_ZMIN/ZMAX_[0-15]`, `PA_CL_VPORT_*_[0-15]`: viewport/scissor and viewport transform/depth range state for up to 16 viewports.
- `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, `PA_SC_TILE_STEERING_OVERRIDE`, `PA_SC_SCREEN_EXTENT_CONTROL`: raster backend/tile steering and shader-engine mapping fields.
- `SPI_PS_INPUT_CNTL_[0-31]`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_PS_IN_CONTROL`, `SPI_INTERP_CONTROL_0`, `SPI_BARYC_CNTL`: pixel shader input interpolation, barycentric, default attribute, sprite texture, and FP16 interpolation controls. Entries `0-19` include `CYL_WRAP` and `PT_SPRITE_TEX`; entries `20-31` visibly omit those fields.
- `DB_DEPTH_CONTROL`, `DB_STENCIL_CONTROL`, `DB_STENCILREFMASK`, `DB_STENCILREFMASK_BF`, `DB_EQAA`, `DB_SHADER_CONTROL`: depth/stencil test, EQAA/sample behavior, shader depth/stencil export, mask export, and ordered pixel shader related state.
- `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_CL_NANINF_CNTL`, `PA_CL_UCP_*`: clip-plane enable/control, viewport transform enable, vertex shader output sideband selection, and NaN/Inf handling.
- `PA_SU_SC_MODE_CNTL`, `PA_SU_LINE_STIPPLE_*`, `PA_SU_PRIM_FILTER_CNTL`, `PA_SU_SMALL_PRIM_FILTER_CNTL`, `PA_SU_POINT_*`, `PA_SU_LINE_CNTL`, `PA_SU_OVER_RASTERIZATION_CNTL`: primitive setup, culling, polygon mode, line stipple, point/line sizing, small primitive filtering, and over-rasterization.
- `VGT_*` registers such as `VGT_DRAW_INITIATOR`, `VGT_DMA_BASE`, `VGT_MULTI_PRIM_IB_RESET_INDX`, `VGT_OUTPUT_PATH_CNTL`, `VGT_HOS_*`: draw initiation, DMA base address fields, primitive restart, output path, and tessellation-related controls.
- `CP_PERFMON_CNTX_CNTL`, `CP_PIPEID`, `CP_RINGID`, `CP_VMID`: command processor context identity/performance monitor fields.

Dependencies are implicit: users must include the matching register-offset/address header for the same GC/GFX9 block, plus driver helper macros or write paths that apply `SHIFT`/`MASK` values. This header alone does not define register addresses, enums for field values, or helper functions.

Integration role is ABI/hardware-facing: these constants encode the bit layout expected by AMD GFX9 hardware. Kernel driver code, packet builders, debug dumps, and register programming paths can use them to set exact fields without hard-coded literals. Because the names are hardware-register names, they also act as a stable bridge between vendor register specifications and C code.

Risks are mostly correctness and maintenance risks. Any wrong shift/mask silently programs the wrong hardware bits. Repeated generated blocks make manual edits error-prone, especially numbered series like viewport/scissor registers and `SPI_PS_INPUT_CNTL_[0-31]`. The chunk is a partial file view and starts mid-context, so include guards, generation comments, neighboring register definitions, and any local conventions are not visible here.

Study notes: read these macros as a register map rather than normal C logic. For a field value, the usual operation is to mask/shift into a 32-bit register word; for decoding, mask then shift down. Pay attention to repeated per-MRT, per-viewport, and per-input patterns, and to visible exceptions such as `SPI_PS_INPUT_CNTL_20+` having fewer fields than `0-19`.

### Chunk 8: `chunk-4c94f7e877fc-00008-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

Partial chunk of a generated-style AMDGPU register bitfield header for GC 9.0 shader/graphics registers. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The chunk begins and ends mid-file, so header guards, includes, generation metadata, and surrounding register groups are not visible.

Purpose: provide symbolic bit positions and masks for programming AMD GC 9.0 graphics hardware registers. Callers can compose, extract, and validate packed 32-bit register values without hardcoding bit constants.

Important visible register groups include:

- VGT geometry/input assembly state: `VGT_GS_MODE`, `VGT_GS_ONCHIP_CNTL`, `VGT_SHADER_STAGES_EN`, `VGT_LS_HS_CONFIG`, `VGT_TF_PARAM`, `VGT_STRMOUT_*`, `VGT_DMA_*`, `VGT_PRIMITIVEID_*`, `VGT_GS_*`.
- PA/SC rasterization and sample state: `PA_SC_MODE_CNTL_0`, `PA_SC_MODE_CNTL_1`, `PA_SC_AA_CONFIG`, `PA_SC_AA_SAMPLE_LOCS_*`, `PA_SC_AA_MASK_*`, `PA_SC_BINNER_CNTL_*`, `PA_SC_CONSERVATIVE_RASTERIZATION_CNTL`, `PA_SC_NGG_MODE_CNTL`.
- DB depth/stencil related state: `DB_HTILE_SURFACE`, `DB_SRESULTS_COMPARE_STATE*`, `DB_PRELOAD_CONTROL`, `DB_ALPHA_TO_MASK`.
- CB color buffer render target state: repeated `CB_COLOR0` through `CB_COLOR7` families for base addresses, view, info, attributes, DCC control, CMASK/FMASK/DCC metadata bases, and clear words.
- CP command processor/status/control state under visible `addressBlock: gc_gfxudec`: EOP addresses/data/fences, streamout counters, pipe stats, scratch registers, append/atomic preop registers, semaphore wait/signal addresses, DMA controls, coherency controls, IB/ring offsets/bases/sizes, and completion/predicate/metadata/indirect draw/dispatch address fields.

Dependencies are purely preprocessor-level: this chunk declares constants only, with no functions, types, includes, or runtime logic visible. It is intended to be included by AMDGPU driver C sources or other generated register headers that already know the register addresses and use these masks for MMIO/register packet programming.

Integration role: this file is ABI/binary-tooling relevant because these constants encode hardware register layouts. Any change to a shift or mask changes the bitstream sent to the GPU command processor or written to MMIO/context registers. The repeated `CB_COLORn_*` blocks show a consistent render-target slot layout, while CP address fields expose alignment requirements through low-address masks such as `0xFFFFFFFCL`, `0xFFFFFFF8L`, and shifts of `0x2`, `0x3`, or `0x5`.

Risks:

- These definitions are easy to misuse manually: values must be shifted before masking, and fields with full-width masks such as `0xFFFFFFFFL` have no spare bits for validation.
- Several names include `RESERVED`, `DEPRECATED`, or `OBSOLETE`; code should avoid assigning semantic meaning beyond the visible field names.
- Some macro names are awkward by construction, e.g. `PA_SC_MODE_CNTL_1__KILL_PIX_POST_DETAIL_MASK_MASK` and `VGT_STRMOUT_CONFIG__RAST_STREAM_MASK_MASK`, where the field itself contains `MASK`.
- Address high fields are often only 16 bits or 8 bits, so callers must match the hardware address granularity and split addresses correctly.
- Because the chunk starts/ends mid-file, do not assume this is a complete register set or that all related address macros are visible here.

Study notes: read this as hardware data, not algorithmic code. Group macros by register prefix, then pair each `__SHIFT` with the matching `_MASK`. The most useful learning path is to trace one subsystem at a time: VGT for draw/topology setup, PA/SC for rasterization/MSAA/binning, CB for color render target layout and compression metadata, and CP for command processor DMA, fences, counters, coherency, and indirect buffer control.

### Chunk 9: `chunk-4c94f7e877fc-00009-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

Partial view of a generated AMDGPU GC 9.0 shader/register mask header. This chunk consists entirely of C preprocessor constants defining bit shifts and masks for GPU register fields. It has no functions, types, includes, or executable logic in the visible range.

Purpose:
- Provides symbolic `__SHIFT` and `__MASK` constants for packing/unpacking fields in AMD GC 9.0 graphics, command processor, shader, cache, GDS, and performance-monitor registers.
- The naming pattern is consistent: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Important register groups visible:
- Command processor / draw state: `CP_DISPATCH_INDR_ADDR_HI`, `CP_INDEX_BASE_ADDR(_HI)`, `CP_INDEX_TYPE`, `CP_SAMPLE_STATUS`, `CP_ME_COHER_*`, `CP_PERFMON_CNTL`, `CP_DRAW_*`.
- Geometry / vertex input: `VGT_*`, `IA_MULTI_VGT_PARAM`, `WD_*`.
- Raster / screen trap state: `PA_SC_*`, `PA_SU_*`.
- Shader/thread tracing: `SQ_THREAD_TRACE_*`, including base, size, masks, mode, status, write pointer, user data.
- Shader/cache controls: `SQC_CACHES`, `SQC_WRITEBACK`.
- GDS atomic/resource/OA controls: `GDS_*`.
- SPI configuration: `SPI_CONFIG_CNTL*`.
- Performance counters:
  - Counter data registers in `gc_perfddec`: `*_PERFCOUNTER*_LO/HI`.
  - Select/config registers in `gc_perfsdec`: `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, `*_FILTER`, `RLC_SPM_*`.
  - UTCL2 / VM L2 counters: `ATC_L2_PERFCOUNTER_*`, `MC_VM_L2_PERFCOUNTER_*`.

Dependencies and integration role:
- Intended to be included by AMDGPU driver code that writes MMIO/register fields or decodes hardware state.
- Complements address/register-name headers: this file provides field layout, not register offsets.
- These constants are ABI-adjacent for kernel-to-hardware interaction: incorrect values would program hardware registers incorrectly.

Risks:
- High risk from manual edits: masks and shifts encode hardware specification details and should stay generated/source-of-truth aligned.
- Some fields use full-width masks such as `0xFFFFFFFFL`; consumers must use suitably sized unsigned arithmetic to avoid sign-extension or truncation surprises.
- Reserved/unused fields are explicitly defined in several registers; writing them accidentally may violate hardware expectations.
- The visible chunk begins and ends mid-file, so include guards, generation metadata, and surrounding register context are not visible here.

Study notes:
- Repeated counter patterns show how each GPU block exposes low/high data registers and separate select registers.
- Many select registers pack multiple event selectors plus counter/SPM/perf modes into one 32-bit register.
- `SQ_THREAD_TRACE_*` is a useful cluster for studying shader trace capture setup: buffer base/size, token masks, shader-stage masks, status, and write pointer are all represented.

### Chunk 10: `chunk-4c94f7e877fc-00010-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

Partial view of an AMD GPU register bitfield mask header for GC 9.0 shader/graphics-core registers. The visible code is entirely preprocessor definitions mapping register fields to `__SHIFT` and `__MASK` constants, intended for low-level MMIO register composition/extraction in the AMD DRM driver.

Purpose:
- Provides bit positions and masks for GPU performance monitoring, RLC control/status, power gating, clock gating, UTCL1/UTCL2 translation controls, SRM/GPM command interfaces, and CGTS per-CU power/control registers.
- No executable logic appears in this chunk; it is ABI/hardware-interface metadata used by C code elsewhere.

Important symbol groups:
- `RLC_SPM_*`: streaming performance monitor setup, mux select, sample delay, segment/ring controls, interrupt status, and memory-client controls.
- `RLC_PERFMON_*`, `RLC_PERFCOUNTER*`, `RMI_PERFCOUNTER*`: performance-counter selection, modes, reset/control, IOV counter address/data fields.
- `ATC_L2_PERFCOUNTER*_CFG`, `MC_VM_L2_PERFCOUNTER*_CFG`: L2 and VM L2 perf-counter configuration fields with `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR`.
- `RLC_CNTL`, `RLC_STAT`, `RLC_SAFE_MODE`, `RLC_GPM_STAT`: core RLC enable, busy/status, safe-mode handshakes, power-state sequencing state.
- `RLC_PG_*`, `RLC_CGCG_*`, `RLC_CGTT_MGCG_OVERRIDE`: graphics power gating, clock gating/light sleep, delays, overrides, and 3D-specific variants.
- `RLC_SERDES_*`: read/write control, master masks, busy status, and indexed readback fields.
- `RLC_SRM_*`: save/restore memory controls, ARAM/DRAM address/data, GPM/RLCV commands, FIFO status, indexed control address/data registers.
- `RLC_GPM_UTCL1_*`, `RLC_SPM_UTCL1_*`, `RLC_PREWALKER_UTCL1_*`: UTCL1 controls, error capture, status, and prewalker trigger/address/size fields.
- `CGTS_*`: graphics clock/power state control registers, including repeated per-CU control macros such as `CGTS_CU0_SP0_CTRL_REG`, `CGTS_CU*_LDS_SQ_CTRL_REG`, `CGTS_CU*_TA_SQC_CTRL_REG`, and `CGTS_CU*_TD_TCP_CTRL_REG`.

Dependencies and integration:
- Depends only on the C preprocessor; no includes or types are visible in this chunk.
- These constants are meant to pair with register address definitions from adjacent AMD ASIC register headers and with driver helpers that shift/mask field values.
- The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which allows shared register-write helpers to be used consistently across the AMDGPU driver.

Risks:
- Values are hardware ABI: incorrect masks or shifts can corrupt GPU register programming, causing hangs, bad power-management behavior, invalid perf counters, or VM/translation faults.
- Several registers include large `RESERVED_MASK` regions; callers must preserve or correctly zero reserved bits according to hardware requirements.
- Repeated per-CU `CGTS_*` definitions are highly mechanical; copy/paste or generator errors are plausible and hard to detect by normal compilation.
- The chunk starts and ends mid-file, including an incomplete trailing `CGTS_CU8_TA_SQC_CTRL_REG__TA_OVERRIDE__SHIFT` line, so file-level guards, provenance, generation comments, and subsequent definitions are not visible.

Study notes:
- Treat this file as generated hardware metadata, not handwritten algorithmic code.
- When using a field, apply the mask after shifting and preserve unrelated fields during read-modify-write.
- Compare field widths implied by masks before assigning values, especially for VMID, CU masks, counter IDs, timer delays, and command sizes.
- For debugging, group symbols by register prefix: `RLC_` for run-list/controller/power firmware paths, `RMI_`/`ATC_L2_`/`MC_VM_L2_` for perf/translation blocks, and `CGTS_` for clock-gating/power-state controls.

### Chunk 11: `chunk-4c94f7e877fc-00011-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

This chunk is a generated-style AMD GFX9 register field mask/shift header. It exposes preprocessor constants for bitfield extraction and construction in GPU MMIO register programming. The visible section is entirely `#define` data: no functions, structs, includes, or executable logic.

Important symbol families:

- `CGTS_CU*_..._CTRL_REG`: per-compute-unit clock/power gating control fields for CUs 8 through 15, plus later `TCPI` controls for CUs 0 through 15.
- Repeated fields include unit activity values and overrides: `SP00`, `SP01`, `SP10`, `SP11`, `LDS`, `SQ`, `TA`, `SQC`, `TD`, `TCPF`, `TCPI`, with paired `__SHIFT` and `_MASK` macros.
- `CGTT_*_CLK_CTRL`: clock gating controls for graphics blocks such as `SPI`, `PC`, `BCI`, `VGT`, `IA`, `WD`, `PA`, `SC`, `SQ`, `SQG`, `SX`, `TD`, `TA`, `TCPI`, `TCI`, `GDS`, `DB`, `CB`, `TCC`, `TCA`, `CP`, `CPF`, `CPC`, `RLC`, `RMI`, and `TCPF`.
- Common `CGTT` layout: low bits define `ON_DELAY` and `OFF_HYSTERESIS`; high bits define soft stall, soft override, core override, debug/perf enable, or register override controls.
- `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`: force-CU-on masks split by shader hardware halves: `FORCE_CU_ON_SH0` in bits 0-15 and `FORCE_CU_ON_SH1` in bits 16-31.
- `SQ_POWER_THROTTLE` and `SQ_POWER_THROTTLE2`: fields for min/max power, phase offset, max power delta, interval sizing, ratio, and reference clock selection.
- Address block markers visible as comments: `gc_ea_pwrdec`, `gc_utcl2_vmsharedhvdec`, and `gc_hypdec`.
- `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`: SR-IOV-style virtual function framebuffer size/offset fields, each split into low 16-bit size and high 16-bit offset.
- `VM_IOMMU_*`, `VM_PCIE_ATS_CNTL`, and `VM_PCIE_ATS_CNTL_VF_*`: IOMMU, MARC, and PCIe ATS enable/control masks.
- `CP_HYP_*`, `CP_PFP_*`, `CP_ME_*`: command processor microcode address/data and RAM access field definitions. The chunk ends mid-symbol at `CP_CE_UCODE_ADDR__`.

Dependencies are implicit: C/C++ kernel code can include this header and combine these masks with register addresses from companion ASIC register headers. The macros use `L`-suffixed integer literals, so users should be mindful of signedness and width when shifting, masking, or assigning to narrower types.

Integration role: this file is ABI/binary-tooling relevant because the constants encode hardware register layouts. Driver code that powers, clocks, virtualizes, or uploads firmware to GFX9 GPU blocks depends on these exact bit positions matching silicon documentation.

Risks:

- This chunk begins and ends mid-file; surrounding include guards, register address definitions, and later `CP_CE_UCODE_ADDR` fields are not visible.
- Repetitive generated macros are easy to mistype if edited manually; a single mask/shift mismatch would silently program the wrong hardware bit.
- Reserved/spare fields such as `RESERVED`, `SPARE`, and high-bit override fields should not be written casually.
- Some fields use full-width masks like `0xFFFFFFFFL`; callers need unsigned-safe handling to avoid sign-extension surprises on unusual build contexts.

Study notes: treat each macro name as `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK`. To set a field, clear with `_MASK`, then OR in `(value << __SHIFT) & _MASK`. Repeated CU/VF patterns are useful for recognizing array-like hardware instances, but this header itself provides no iteration helpers or semantic validation.

### Chunk 12: `chunk-4c94f7e877fc-00012-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

This chunk is a generated AMD GC 9.0 register field mask/shift header. It provides C preprocessor constants for bitfield extraction and construction, mostly in the `REG__FIELD__SHIFT` and `REG__FIELD_MASK` naming pattern. The visible portion is data-only: no functions, types, includes, or executable logic.

Important symbol groups visible here:

- Command processor and RLC microcode access: `CP_CE_UCODE_*`, `CP_MEC_ME*_UCODE_*`, `RLC_GPM_UCODE_*`, `RLC_GPU_IOV_UCODE_*`.
- GRBM indexing/control: `GRBM_GFX_INDEX_SR_*`, `GRBM_GFX_CNTL_SR_*`, `GRBM_CAM_*`, including broadcast and per-SE/SH/instance selectors.
- GPU IOV / virtualization controls: `RLC_GPU_IOV_*` fields for VF enablement, scheduler registers, active function IDs, doorbell status/set/clear, VM/SDMA busy status, virtual reset request, SMU/RLC responses, interrupts, scratch registers, and SDMA preempt/save/restore status.
- CAC indirect blocks: `GC_CAC_*` and `SE_CAC_*` define clock/activity counter control, override select/value, weight registers, and accumulator fields across many graphics blocks such as `SQ`, `SPI`, `TCC`, `TCP`, `TD`, `CU`, `UTCL2_*`, `EA`, `RMI`.
- SQ debug and wave state: `SQ_DEBUG_STS_*`, `SQ_WAVE_MODE`, `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, `SQ_WAVE_HW_ID`, `SQ_WAVE_GPR_ALLOC`, `SQ_WAVE_LDS_ALLOC`, `SQ_WAVE_IB_*`, `SQ_WAVE_PC_*`, `SQ_WAVE_INST_*`, `SQ_WAVE_TTMP*`, `SQ_WAVE_EXEC_*`, and SQ interrupt word layouts.
- DIDT/EDC power-throttling controls: repeated `DIDT_SQ_*`, `DIDT_DB_*`, `DIDT_TD_*`, and partial `DIDT_TCP_*` definitions for control, min/max power, stall patterns, weights, EDC thresholds/status/delay/overflow, and rolling power delta.

Dependencies are implicit: this header is meant to be consumed by AMDGPU driver code that already knows the corresponding register addresses, likely from companion `*_offset.h` files. These macros are ABI/binary-tooling-relevant because they encode hardware-visible bit layouts; callers combine masks and shifts with MMIO register reads/writes.

Integration role: it acts as the field-layout companion for GC 9.0 ASIC register programming. Driver code can use these constants to set individual hardware fields without hardcoding bit positions. The `addressBlock` comments (`gccacind`, `secacind`, `sqind`, `didtind`) segment the register namespace by indirect hardware block.

Risks and gotchas:

- This chunk starts mid-definition (`UCODE_ADDR__SHIFT 0x0`) and ends mid-line, so file-level guards, includes, preceding register groups, and later `DIDT_TCP_*` definitions are not visible.
- Many registers reserve or mark unused bit ranges. Writers must preserve or correctly program these fields according to hardware rules; masks alone do not specify safe values.
- Several patterns repeat across hardware blocks with subtle width differences, e.g. DB EDC stall delays use 6-bit fields while SQ/TD/TCP versions shown use 8-bit fields.
- Mask constants use `L` suffixes and are intended for 32-bit register fields; careless signed arithmetic or missing casts in consumers can cause issues around high-bit masks like `0x80000000L`.
- Names like `OVRRD_*` appear as generated spellings and should not be “fixed” locally unless the whole generated header pipeline changes.

Study notes: treat this as generated hardware specification data, not hand-written logic. When reading users of this file, pair each mask with its shift and the matching register address macro. For debugging GPU hangs or power/throttling behavior, the most relevant visible sections are `SQ_WAVE_*`, `SQ_DEBUG_STS_*`, `RLC_GPU_IOV_*`, and `DIDT_*`.

### Chunk 13: `chunk-4c94f7e877fc-00013-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

**Purpose:**  
This chunk is a register bitfield mask/shift header for AMD GC 9.0 GPU hardware. It defines C preprocessor constants for Dynamic Inductive Droop Throttling (`DIDT`) and Error Detection/Correction (`EDC`) related registers, especially DBR, TCP, TA, TCI, and TD blocks.

**Important symbols/configuration:**  
The file exposes only `#define` constants, grouped by hardware register comments. Each register field generally has a `__SHIFT` and `MASK` macro, for example:

- `DIDT_DBR_CTRL0__*`: enables/reset/clock override/stall/tuning/auto-release/high-power threshold controls.
- `DIDT_DBR_CTRL1/2`: min/max power, max power delta, interval sizing, interval ratio.
- `DIDT_DBR_CTRL3`: GC DIDT enable, throttle policy, stall selection/force/delay, level-combine enables.
- `DIDT_DBR_STALL_PATTERN_*` and `DIDT_DBR_EDC_STALL_PATTERN_*`: packed 15-bit stall pattern fields.
- `DIDT_DBR_WEIGHT0_3`, `WEIGHT4_7`, `WEIGHT8_11`: four packed 8-bit weights per register.
- `DIDT_DBR_EDC_CTRL/STATUS/OVERFLOW/ROLLING_POWER_DELTA`: EDC enable/reset/status/throttle/overflow/power-delta fields.
- `*_STALL_EVENT_COUNTER`: 32-bit event counters for SQ, DB, TD, TCP, DBR.
- `TA_EDC_CNT`, `TCI_EDC_CNT`, `TCP_EDC_CNT_NEW`, `TD_EDC_CNT`: compact 2-bit EDC event counters for named internal RAM/FIFO structures.

**Dependencies:**  
No functions, types, or includes are visible in this chunk. The constants are intended to be consumed by AMDGPU driver code that reads/writes MMIO registers using these masks and shifts. The trailing `#endif` indicates this is the end of a guarded header, but the guard name is outside the visible chunk.

**Integration role:**  
This header is ABI/binary-tooling-relevant because it encodes hardware register layout. Driver code can compose register values by shifting field values with `__SHIFT` and masking with `MASK`, or decode hardware register reads using the same constants. The naming convention ties each macro to a specific register and field, making it suitable for generated or semi-generated register access code.

**Risks:**  

- Incorrect masks or shifts would silently program wrong hardware bits, potentially affecting GPU power throttling, stalls, or EDC reporting.
- Several `UNUSED_*` masks cover reserved bits; callers should avoid writing arbitrary values into those fields.
- Packed counter fields are mostly 2-bit wide in the EDC count registers, so consumers must expect saturation/wrap behavior depending on hardware semantics, which are not described here.
- The chunk starts mid-definition: `G_POWER_DELTA_OVERFLOW_MASK` appears without its full macro name prefix, so this partial view cannot verify the preceding register group.

**Study notes:**  

- The DIDT DBR area controls power-throttling behavior through thresholds, power deltas, stall policies, and stall patterns.
- EDC-related fields distinguish SEC/DED/SED style counters across GPU sub-block FIFOs/RAMs.
- Most full-register counters use `0xFFFFFFFFL`; packed status/control fields require careful mask-and-shift handling.
- Treat this file as a hardware contract, not business logic: correctness depends on matching the ASIC register specification.
