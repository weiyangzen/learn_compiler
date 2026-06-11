# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx.xml/chunk-f60d23f32d89-00001-of-00002_research.md` |
| 2 | 262144-275800 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx.xml/chunk-f60d23f32d89-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f60d23f32d89-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx.xml`

**Purpose:** XML register database for Freedreno/MSM Adreno A6xx-family GPUs, also covering visible A7xx and A8xx variants. It defines MMIO register offsets, bitfields, enums, arrays, address alignment, register usage categories, and variant-specific layout differences for generated register headers/tools.

**Dependencies:** Imports common Adreno/Freedreno schema data: `freedreno_copyright.xml`, `adreno_common.xml`, `adreno_pm4.xml`, A6xx/A7xx/A8xx enums, perf counters, and descriptors. Many field types depend on imported symbols such as `a6xx_format`, `a6xx_tile_mode`, `a3xx_msaa_samples`, `adreno_compare_func`, `a5xx_address_mode`, `vgt_event_type`, and `a3xx_regid`.

**Important structure and symbols:**
- Root domain: `<domain name="A6XX" width="32" prefix="variant" varset="chip">`.
- Register usage convention is documented up front:
  - `cmd`: command-buffer/global setup style state.
  - `rp_blit`: renderpass/blit state, likely overwritten by render/blit command streams.
  - `init`: initialization-oriented state appears on some registers.
- Interrupt and fault state:
  - `A6XX_RBBM_INT_0_MASK`, `A6XX_CP_INT`, `A8XX_CP_GLOBAL_INT_MASK`, `A8XX_CP_INTERRUPT_STATUS_MASK_PIPE`, `A8XX_CP_HW_FAULT_STATUS_MASK_PIPE`.
  - CP fault/protection bitsets: `a6xx_cp_protect_status`, `a6xx_cp_protect_cntl`, `a8xx_cp_protect_cntl`.
- CP/ringbuffer/debug/control blocks:
  - `CP_RB_*`, `CP_SQE_*`, `CP_AQE_*`, `CP_CONTEXT_SWITCH_*`, `CP_PROTECT*`, `CP_ROQ_*`, `CP_ALWAYS_ON_*`, `CP_APERTURE_CNTL_*`.
  - A8xx introduces pipe/global naming and LPAC/BV/AQE split registers.
- RBBM/perf/debug:
  - `RBBM_STATUS*`, `RBBM_INT_*`, clock-control registers, perf counter arrays, pipe stat counters, secure video/TSB registers, DBGC debug bus and A8xx scoped perf registers.
- Memory/cache/interconnect:
  - UCHE, VBIF, GBIF register blocks, including variant movement of offsets and A8xx CCHE additions.
- Graphics pipeline state:
  - VSC binning/visibility stream registers.
  - GRAS clip, scissor, viewport, LRZ, VRS/foveation, A2D blit, raster state.
  - RB render target/depth/stencil/blend/resolve/CCU/GMEM/flag-buffer state.
  - VPC/PC geometry, clip/cull, streamout, stereo/multiview, tessellation, visibility stream, draw/event initiators.
  - VFD vertex fetch state.
  - SP shader program state for VS/HS/DS/GS/PS/CS, private memory, bindless bases, UAVs, constants, workgroup/NDRANGE, interpolation/sysval registers.
  - TPL1 texture/filter/border/A2D source state.

**Integration role:** This file is ABI/binary-tooling relevant because register names, offsets, bitfield packing, shifts, address alignment, and variant guards are likely consumed by code generators for DRM/MSM kernel headers, Mesa/Freedreno tooling, command stream decoders, crash dumps, and register tracing. The `usage` annotations also encode how generated tooling should classify state emission.

**Risks and sharp edges:**
- Same register names often have different offsets or layouts by variant, especially A6xx/A7xx vs A8xx.
- Some offsets are intentionally reused with variant guards; incorrect variant resolution would generate conflicting or wrong definitions.
- Several fields are explicitly guessed, unknown, or based on observed blob/kernel behavior (`UNKNOWN_*`, `UNK*`, TODO comments).
- Address fields use meaningful `align`, `shr`, and `type="address"`/`waddress"` metadata; dropping these would corrupt packet/register encoding.
- A8xx adds broader pipe/global/LPAC/BV split state, making assumptions from A6xx/A7xx unsafe.
- Some comments mention write-only/special registers and auto-increment ports, e.g. `VPC_SO_MAPPING_PORT`; tooling must not treat all registers as ordinary readable state.

**Study notes:**
- Track variant guards first; most complexity is not the field name but which GPU generation owns that layout.
- The `cmd` vs `rp_blit` distinction is central for understanding command-buffer state lifetime.
- Repeated paired blocks across GRAS/RB/SP/VPC often mirror each other but are not always identical.
- Comments are unusually valuable here: they document reverse-engineered behavior for LRZ, CCU cache sizing, private memory layout, shader preambles, streamout mapping, and compute dispatch tiling.
- This chunk ends inside `SP_CS_WGE_CNTL`; subsequent fields and closing structure are not visible here.

### Chunk 2: `chunk-f60d23f32d89-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx.xml`

This chunk is an XML register database for Qualcomm Adreno A6xx/A7xx/A8xx GPU register definitions. It describes command, initialization, debug, power-domain controller, and miscellaneous register layouts used by generated register headers or tooling.

Purpose:
- Defines SP/HLSQ compute and graphics state registers, event initiator registers, bindless descriptor base registers, shared constants, debug bus controls, PDC registers, and CX miscellaneous fuse/status registers.
- Uses `variants` to separate A6XX, A7XX, A8XX, and forward-compatible register layouts.
- Encodes bitfields and typed fields so downstream code can generate masks, shifts, enum-typed helpers, and register names.

Important symbols/configuration:
- `SP_CS_NDRANGE_7`: A7XX+ compute local workgroup size fields `LOCALSIZEX/Y/Z`.
- `HLSQ_CS_BINDLESS_BASE` and `HLSQ_BINDLESS_BASE`: A6XX bindless descriptor base arrays, with 64-bit `DESCRIPTOR`, `DESC_SIZE`, and shifted address field.
- `SP_UPDATE_CNTL`: multiple variant-specific layouts:
  - A6XX includes stage state invalidation, UAV invalidation, shared const invalidation, and 5-bit bindless masks.
  - A7XX expands bindless masks to 8 bits.
  - A8XX only lists per-stage state bits in this chunk.
- `HLSQ_SHARED_CONSTS`: A6XX command register enabling shared constants, documented as Vulkan push-constant-related behavior.
- `CP_EVENT_START`, `CP_EVENT_END`, `CP_2D_EVENT_START`, `CP_2D_EVENT_END`: special event sequence markers with `STATE_ID`.
- `A6XX_PDC`: GPU power-domain controller/TCS command registers.
- `A6XX_CX_DBGC` and `A7XX_CX_DBGC`: debug bus selector/control registers; A7XX shifts `PING_BLK_SEL`.
- `A6XX_CX_MISC`: cache control, retention, slice enable, software fuse, and frequency limit status registers.

Dependencies:
- References externally defined types/enums such as `a6xx_bindless_descriptor_size`, `a6xx_const_ram_mode`, `a6xx_xs_const_config`, `a5xx_address_mode`, and `vgt_event_type`.
- Relies on the surrounding XML schema supporting `domain`, `reg32`, `reg64`, `array`, `bitfield`, `variants`, `usage`, `type`, `align`, `shr`, and `varset`.

Integration role:
- Serves as source data for register generation in the DRM MSM/Adreno stack.
- `usage="cmd"`, `usage="init"`, and `usage="rp_blit"` annotate registers likely used by command emission, initialization paths, or renderpass/blit support.
- Variant-specific duplicate names at different offsets allow common symbolic names while preserving generation-specific addresses.

Risks:
- Same register names appear with different offsets and layouts across variants; consumers must select the correct chip variant.
- Unknown registers such as `HLSQ_UNKNOWN_BE00`, `SP_UNKNOWN_0CE2`, etc. are intentionally incomplete and may encode undocumented hardware behavior.
- Bitfield differences in `SP_UPDATE_CNTL` and debug bus selectors are easy places for cross-generation bugs.
- Comments contain uncertainty, e.g. “I think only the low bit is actually used?” and “Don’t know if these are SP,” so these definitions should be treated as reverse-engineered rather than authoritative.

Study notes:
- Pay close attention to `variants`; the same symbolic register can mean different offsets or valid fields on A6XX vs A7XX/A8XX.
- The documented event sequence around `CP_EVENT_START/END` is important for understanding context rolls and event-triggered state updates.
- Shared constants are described in detail and appear tied to Vulkan push constants and `CP_LOAD_STATE6` behavior.
- Bindless base arrays use shifted addresses, so generated accessors must preserve address alignment semantics.
