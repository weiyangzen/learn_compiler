# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h/chunk-72efe5532fe7-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h/chunk-72efe5532fe7-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h/chunk-72efe5532fe7-00003-of-00004_research.md` |
| 4 | 786432-1006272 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h/chunk-72efe5532fe7-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-72efe5532fe7-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`

This chunk is a generated-style AMD GFX 7.2 register bitfield header. It defines preprocessor constants for register field masks and shift values, using the consistent pattern `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. The file has no functions, types, storage, or runtime behavior; its role is ABI/hardware-interface support for code that composes, extracts, or documents GPU register values.

Important covered register groups include color buffer state (`CB_*`), command processor and queue/ring control (`CP_*`, `CPC_*`, `CPF_*`, `CPG_*`), depth buffer state (`DB_*`), graphics backend/tile configuration (`GB_*`, `CC_*`, `GC_USER_*`), reliability/error signature registers (`RAS_*`), and graphics register bus manager status/control (`GRBM_*`). Repeated families such as `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `CB_COLOR0_*` through `CB_COLOR7_*`, `GB_TILE_MODE0` through `GB_TILE_MODE31`, and queue/pipe/ring interrupt/status registers encode per-target or per-pipe hardware layouts.

Dependencies are minimal and C-preprocessor-only: the header uses an include guard `GFX_7_2_SH_MASK_H` and exposes constants to any C/C++ translation unit that includes it. It is expected to be paired with register address headers or helper macros elsewhere, but those are not visible in this chunk.

Integration-wise, these constants are likely consumed by AMD DRM driver code when programming registers, parsing status/debug registers, setting command processor rings/queues, configuring render targets/depth surfaces, and handling GPU interrupts or performance counters. The mask/shift separation supports common idioms like `(value << FIELD__SHIFT) & FIELD_MASK` and `(reg & FIELD_MASK) >> FIELD__SHIFT`.

Risks are mostly correctness and maintenance risks: a wrong mask or shift silently programs hardware incorrectly; duplicate patterned definitions are easy to mis-edit; reserved/obsolete fields are still exposed and may be unsafe if reused blindly; and address-like fields often encode alignment through low-bit shifts such as `ADDR_LO__SHIFT 0x2`, `BASE_256B`, or `SEM_ADDR_LO__SHIFT 0x3`, so callers must pass units expected by the hardware. This chunk ends mid-definition at `GRBM_STATUS2__ME2PIPE0_RQ_PENDING_MASK 0`, so the visible source is incomplete and cannot establish the final contents or closing guard.

Study notes: read this as a hardware contract, not algorithmic code. Group symbols by prefix first (`CB`, `CP`, `DB`, `GB`, `GRBM`) and then by repeated register instance. Pay special attention to fields ending in `_ENABLE`, `_STATUS`, `_BUSY`, `_BASE`, `_ADDR`, `_VMID`, `_PRIORITY`, and `_CACHE_POLICY`, because they usually participate in driver control flow, synchronization, memory addressing, or queue isolation.

### Chunk 2: `chunk-72efe5532fe7-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`

This chunk is a generated-style AMD GFX 7.2 register bitfield mask header. It defines C preprocessor constants for register fields as `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, letting driver code construct, extract, and test hardware register values without hard-coded bit positions.

Important symbol families visible here include `GRBM_*` graphics register bus manager status/reset/debug/perfcounter fields, `PA_CL_*`, `PA_SU_*`, and `PA_SC_*` primitive assembly, setup, clipping, scissor, rasterization, MSAA, viewport, and perf/debug fields, `COMPUTE_*` dispatch/program/resource/user-data fields, `RLC_*` run-list controller, power-gating, save/restore, SPM/perfmon, and microcode/debug fields, plus `SPI_*` shader processor input, interpolation, trap/debug, resource reservation, and performance-counter fields. Most full-register data fields use `0xffffffff` with shift `0`; packed control registers expose smaller fields with matching masks and shifts.

Dependencies are implicit: this header is intended to be included by AMDGPU/DRM C sources alongside corresponding register-address headers. It contains no functions, types, includes, or conditional compilation in the visible chunk. Integration depends on consumers applying masks and shifts consistently when using MMIO/register helper macros.

Its role is ABI/binary-tooling relevant because these constants encode the hardware programming contract for GFX 7.2 ASICs. Mistakes here can cause incorrect register writes, bad status polling, broken shader/compute setup, power-management failures, or misleading debug/performance counter reads.

Risks: the file is highly repetitive and likely generated, so manual edits are error-prone. Several names include doubled `MASK_MASK` patterns, such as `RLC_DYN_PG_STATUS__PG_STATUS_CU_MASK_MASK`, which may be generator output rather than a typo; consumers must use the exact macro names. The chunk begins and ends mid-file, so header guards, generation comments, address-pairing headers, and trailing definitions are not visible. Study this file by grouping macros by hardware block prefix and pairing each field mask with its shift; for writes, preserve reserved bits unless surrounding driver code explicitly programs the whole register.

### Chunk 3: `chunk-72efe5532fe7-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GFX 7.2 shader/graphics blocks. It defines only preprocessor constants, mostly `*_MASK` and `*__SHIFT` pairs, used by driver code to pack, unpack, and test hardware register fields without hard-coded bit arithmetic.

Important visible symbol groups:

- `CGTS_CU*_...`: repeated per-CU clock-gating/test-status controls for `CU0` through `CU15`, covering subblocks such as `SP0`, `SP1`, `LDS`, `SQ`, `TA`, `SQC`, `TD`, and `TCP`. Fields follow a regular low/high halfword pattern: first unit at bits `0..11`, second unit at bits `16..27`, with override and busy override bits.
- `CGTT_*_CLK_CTRL`: clock control definitions for `SPI`, `PC`, `BCI`, `SQ`, `SQG`, `SX`, `TCC`, `TCA`, and `TCS`, including `ON_DELAY`, `OFF_HYSTERESIS`, soft/core/register override bits, and reserved ranges.
- `SPI_*`: shader processor interpolator/program interface fields: wave lifetime limits/status, debug busy flags, trap screen base/mask registers, shader program base/resource/user-data registers for stages `PS`, `VS`, `GS`, `ES`, `HS`, `LS`, plus export/scoreboard/GDS/CSQ fields.
- `SQ_*`: shader queue fields for configuration, cache invalidation, performance counters, thread trace buffer/mode/status/token formats, wave debug state, instruction encoding formats, buffer/image/sampler resource descriptors, flat scratch, indirect debug access, command fields, and interrupt word formats.
- `SX_*`, `TCC_*`, `TCA_*`, `TCS_*`, `TA_*`, `TD_*`, `TCP_*`: export, texture/cache, texture address/data, and texture cache processor control/status/performance/debug fields.
- Instruction format masks are visible for encodings such as `SQ_SOP2`, `SQ_SOP1`, `SQ_SOPC`, `SQ_SOPK`, `SQ_SOPP`, `SQ_VOP1`, `SQ_VOP2`, `SQ_VOP3_*`, `SQ_VOPC`, `SQ_VINTRP`, `SQ_MUBUF_*`, `SQ_MTBUF_*`, `SQ_MIMG_*`, `SQ_FLAT_*`, `SQ_DS_*`, and `SQ_EXP_*`.

Dependencies are implicit C preprocessor use only. The header does not include functions, types, includes, or inline helpers in this chunk. Consumers are expected to combine these masks and shifts with register read/write helpers elsewhere.

Integration role: this file is a hardware ABI map between the AMD DRM driver and GFX 7.2 register layouts. Any code programming shader stages, performance counters, cache controls, thread tracing, trap/debug state, or texture/cache blocks can depend on these exact bit positions.

Risks:

- Values are hardware-contract constants; incorrect edits can silently corrupt register programming.
- The file is highly repetitive, so manual changes are error-prone, especially across CU-indexed and counter-indexed groups.
- Some visible names contain typos or reserved labels, e.g. `UNUNSED`, `Unused`, and `RESERVED`; consumers may depend on the exact macro spelling.
- The chunk begins mid-definition and ends mid-symbol (`TC_CFG_L1_L`), so file guards, includes, comments, and adjacent register definitions are not visible here.

Study notes: treat this as data, not logic. The main pattern is `REGISTER__FIELD_MASK` plus `REGISTER__FIELD__SHIFT`. For understanding usage, search consumers for the full register prefix, not individual generic field names like `DATA_MASK` or `BUSY_MASK`.

### Chunk 4: `chunk-72efe5532fe7-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`

This chunk is a pure register-bitfield definition header for AMD GFX 7.2 shader/graphics hardware. It exposes `#define` pairs of `*_MASK` and `*__SHIFT` constants, intended for packing/unpacking MMIO register fields. The chunk starts mid-definition and ends at the file’s include guard terminator, so it is only a partial view of the full register map.

Important symbol families visible here:
- `TC_CFG_*`: cache policy controls for L1/L2 load/store/atomic behavior and volatile handling. These are dense bitfield tables (`POLICY_0..31`) and look central to texture/cache request policy programming.
- `TCP_WATCH*`: watchpoint address/control registers with address, VMID, mode, and valid bits.
- `TD_CGTT_*`, `TA_CGTT_*`, `CGTT_*_CLK_CTRL`: clock-gating control fields with on-delay, hysteresis, and multiple software override bits.
- `TCI_*`: texture/cache interface status and tuning knobs.
- `GDS_*`: Global Data Share control/status, protection faults, ECC/SECDED counters, atomic op registers, GWS/OA resource management, VMID partitioning, reset masks, perf counters, and debug views.
- `VGT_*`, `IA_*`, `WD_*`: the bulk of the chunk, covering draw initiation, DMA/index setup, tessellation/GS configuration, streamout, shader stage enables, busy/debug state, and perf counter selection/data.
- `DIDT_*`: dynamic power/throttling control blocks for SQ/DB/TD/TCP, with min/max power, interval sizing, and weighting tables.

Dependencies and integration role:
- This header does not contain executable logic; its dependency surface is entirely at compile time. Driver code includes it to form register values by applying these masks/shifts to raw integers.
- It is ABI/binary-tooling relevant because these constants encode the hardware contract directly. Any user of these macros is programming fixed register layouts, so correctness matters at the bit level.
- The repeated naming scheme suggests consumers can mechanically map register-field names to hardware documentation and to corresponding register address constants elsewhere in the codebase, but those address definitions are not visible in this chunk.

Risks and maintenance concerns:
- The file is macro-heavy and untyped; misuse is easy. Writing the wrong field width, forgetting to clear masked bits first, or mixing registers with similar names can silently misprogram hardware.
- Many registers expose reserved/unused bits (`RESERVED`, `UNUSED`, `SPARE`). Consumers must avoid setting them accidentally.
- Debug/perfcounter registers are especially error-prone because they encode selector, mode, and sometimes multiple packed selectors in one word.
- Since this is a generated-style constant table, a bad source generation step would propagate widely and be hard to spot in review.
- The chunk begins mid-token (`OAD_POLICY0...`), so any study based on this slice should assume missing context immediately before it.

Study notes:
- Read this as a hardware schema, not normal C logic. The key unit is the register-field pair: name, mask width, and shift position.
- The densest/high-value areas for understanding runtime behavior are `TC_CFG_*`, `GDS_*`, `VGT_*`, `IA_*`, and `WD_*`, because they control cache policy, shared-memory protection/resources, draw/tessellation/GS setup, and front-end flow.
- The large `*_DEBUG_REG*` and `*_PERFCOUNTER*` blocks indicate strong observability support in this ASIC generation; those macros are likely used for bring-up, validation, or hang diagnosis rather than normal fast paths.
- If continuing research, map these field names to the driver code that composes register values; that is where hardware intent and actual usage become clear.
