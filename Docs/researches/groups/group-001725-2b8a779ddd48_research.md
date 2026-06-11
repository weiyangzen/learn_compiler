## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx_descriptors.xml`
- Purpose: register-description source for A6xx descriptor layouts, defining packed dword formats for texture samplers (`A6XX_TEX_SAMP`), texture/image descriptors (`A6XX_TEX_CONST`), and uniform buffers (`A6XX_UBO`).
- Important symbols/configuration: `A6XX_TEX_SAMP` models filter/clamp/aniso/LOD state across 4 dwords; `A6XX_TEX_CONST` is a 16-dword texture descriptor with tiling, format, swizzle, dimensions, pitch/layer sizes, base/flag addresses, planar metadata, and `varset="chip"` plus `variants="A7XX-"` on `MUTABLEEN`; `A6XX_UBO` is a 2-dword base+size descriptor with size expressed in vec4 units.
- Dependencies: imports `adreno_common.xml`, `adreno_pm4.xml`, and `a6xx_enums.xml`; many fields are typed against shared enums such as `a6xx_tex_filter`, `a6xx_format`, `a6xx_tex_type`, `a3xx_msaa_samples`, and `adreno_compare_func`.
- Integration role: this is the ABI-facing descriptor contract used by tooling/codegen to pack GPU-visible descriptors; it bridges common Adreno enums with A6xx-specific layout decisions like address shifting (`shr="5"`/`shr="12"`), fixed-point radices, and chip-variant fields.
- Risks: multiple intentional overlaps (`MIPLVLS` vs chroma midpoint flags, `PITCH` vs structured-buffer fields, `MIN_LOD_CLAMP` vs `PLANE_PITCH`), comments marking uncertainty (“no idea how many bits for real”, “probably for D3D structured UAVs”), and planar/flag-buffer dual use make automated consumers easy to get wrong.
- Study notes: pay attention to address alignment encoding (`BASE_LO`/`FLAG_LO` shifted by 5), mip/layer size units shifted by 12, and the difference between pre-border `SWAP` and post-border `SWIZ_*` called out in comments.

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx_enums.xml`
- Purpose: A6xx enum catalog for formats, texture/sampler state, shader/debug identifiers, depth/z behavior, tessellation, and a few inline bitsets.
- Important symbols/configuration: `a6xx_format` is the largest table and covers unorm/snorm/int/float, packed YUV/multiplanar, compressed formats, depth/stencil aliases, and an internal sentinel `FMT6_NONE`; other core enums are `a6xx_tex_type`, `a6xx_tex_filter`, `a6xx_tex_clamp`, `a6xx_tex_swiz`, `a6xx_reduction_mode`, `a6xx_fast_border_color`, `a6xx_shader_id`, and `a6xx_debugbus_id`.
- Dependencies: imports common Adreno XML only; this file is then consumed by descriptor/register XML such as `a6xx_descriptors.xml` and later A8xx descriptor files.
- Integration role: supplies the symbolic vocabulary for generated headers/packers so descriptor fields and debug/perf plumbing can be expressed symbolically instead of raw integers.
- Risks: several entries are explicitly speculative or internal-only (`FMT6_NONE`, `A6XX_INVALID_ZTEST`, comments around `a6xx_2d_ifmt` and `A6XX_TEX_IMG_BUFFER`), so downstream code must distinguish true hardware values from driver metadata; format aliases for planar/YUV surfaces are noted as not layout-compatible with nominally similar scalar formats.
- Study notes: the file mixes pure hardware enums with driver conventions; when reading consumers, check comments for semantic traps like early-z/late-z constraints and A7xx-only texture buffer behavior carried in shared enums.

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx_gmu.xml`
- Purpose: register database for GMU and related always-on/power-management/control blocks across A6xx-family chips, plus RSCC-side registers in the same domain.
- Important symbols/configuration: domain `A6XX` uses `prefix="variant"` and `varset="chip"`; inline bitsets define `A6XX_GMU_GPU_IDLE_STATUS`, `A6XX_GMU_OOB`, `A6XX_HFI_IRQ`, and `A6XX_HFI_H2F`; key registers cover firmware versioning, CM3 boot/reset, HFI interrupt queues, power-collapse controls, RPMH voting, always-on counters, and AO interrupt status.
- Dependencies: imports `adreno_common.xml`; uses XML `variants` heavily (`A6XX`, `A7XX`, `A8XX-`, `A6XX-A7XX`) to encode cross-generation address/layout divergence inside one file.
- Integration role: central source for low-level GMU/firmware handshake, power-state telemetry, and interrupt routing definitions that driver code or generated accessors need for bring-up, suspend/resume, and fault handling.
- Risks: same logical register names appear at different offsets for different variants, and some offsets are reused with different field layouts (`GMU_SPTPRAC_PWR_CLK_STATUS`); duplicated entries are present (`GPU_CS_SENSOR_GENERAL_STATUS`, `GPU_CS_AMP_CALIBRATION_DONE`), so consumers must respect variant filters and avoid assuming uniqueness by name or offset alone.
- Study notes: follow the variant annotations first, then the register name. The file spans more than GMU proper: later offsets describe RSCC sequencer/TCS status and GPU current-sensor support, so logical grouping is broader than the filename suggests.

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx_perfcntrs.xml`
- Purpose: performance-counter selector enum source for A6xx GPU blocks.
- Important symbols/configuration: per-block selector enums include `a6xx_cp_perfcounter_select`, `a6xx_rbbm_perfcounter_select`, `a6xx_pc_perfcounter_select`, `a6xx_vfd_perfcounter_select`, `a6xx_hlsq_perfcounter_select`, `a6xx_vpc_perfcounter_select`, `a6xx_tse_perfcounter_select`, `a6xx_ras_perfcounter_select`, `a6xx_uche_perfcounter_select`, `a6xx_tp_perfcounter_select`, `a6xx_sp_perfcounter_select`, `a6xx_rb_perfcounter_select`, `a6xx_vsc_perfcounter_select`, `a6xx_ccu_perfcounter_select`, `a6xx_lrz_perfcounter_select`, and `a6xx_cmp_perfcounter_select`.
- Dependencies: imports `adreno_common.xml` and `adreno_pm4.xml`, though the visible content is purely enum declarations.
- Integration role: gives driver/profiling tooling stable symbolic names for mux values programmed into block-specific perf counter select registers.
- Risks: semantics are block-local and often fine-grained; names alone do not convey counter width, accumulation behavior, or availability on subvariants. Some names contain obvious typos from source truth (`INVISILBE`), which means generated identifiers may preserve imperfect spelling.
- Study notes: the layout is a good map of hardware pipeline structure. A7xx perf files are best compared side-by-side to spot new blocks/capabilities such as VRS, GBIF, UFC, RTU, and extra cache/latency counters.

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a7xx_enums.xml`
- Purpose: A7xx enum definitions for state RAM/statetype IDs, debug bus routing, cluster identifiers, and state-location identifiers.
- Important symbols/configuration: `a7xx_statetype_id` is the dominant table and names many TP/SP/HLSQ RAM/tag/state spaces; `a7xx_state_location` partitions state address spaces; `a7xx_cluster` labels scheduling/placement clusters; `a7xx_debugbus_id` is a large routing map covering BR/BV split blocks, multi-instance RB/CCU/VFD/TP/USP/USPTP, and DP/DSTR-specific debug taps.
- Dependencies: imports common Adreno XML only.
- Integration role: provides symbolic IDs for A7xx state loading/debug infrastructure, reflecting architectural growth versus A6xx, especially more explicit front/back-end partitioning and per-instance debug visibility.
- Risks: numeric spaces are sparse and non-uniform; many identifiers look like firmware or state-loader contract values rather than simple register enums, so reordering or “compacting” would be unsafe. The meaning of some suffixes (`BR`, `BV`, `DSTR`) must come from consumers or other files, not this file alone.
- Study notes: compare `a7xx_statetype_id` to A6xx `a6xx_shader_id` and A8xx `a8xx_statetype_id` to see the progression from older shader-state naming toward richer slice/subsystem state spaces.

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a7xx_perfcntrs.xml`
- Purpose: A7xx performance-counter selector definitions, expanding the A6xx block set and adding newer architectural features.
- Important symbols/configuration: retains A6xx-style block enums but with `A7XX_`-prefixed values and many additions: CP gains cluster fullness/cache/AQE/mesh counters; PC adds mesh and compute/gfx stall counters; HLSQ/SP add LPAC/BV/STCHE/RTU-related counters; RB adds VRS counters; new enums `a7xx_gbif_perfcounter_select` and `a7xx_ufc_perfcounter_select` appear.
- Dependencies: imports common Adreno XML and PM4 XML; otherwise self-contained.
- Integration role: acts as the selector vocabulary for profiling on A7xx, revealing new hardware units and work types exposed to tooling and driver diagnostics.
- Risks: many values are explicitly `RESERVED_*`, so contiguous ranges are not semantically dense; downstream code must not assume every integer maps to a meaningful event. Several counters are architecture-specific enough that name matching with A6xx is only partially safe.
- Study notes: this file is useful for architectural diffing. New categories like mesh, ray tracing (`RTU` in SP counters), VRS, GBIF, and UFC show where A7xx materially departs from A6xx even without seeing the programming registers.

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a8xx_descriptors.xml`
- Purpose: A8xx descriptor layout source for sampler state and a reworked texture memory-object descriptor.
- Important symbols/configuration: `A8XX_TEX_SAMP` is still 4 dwords but repositions fields relative to A6xx, adding `MIPMAPING_DIS` and `MSAA_BOX_FILTERING`; `A8XX_TEX_MEMOBJ` replaces the A6xx monolithic texture constant layout with a 16-dword memobj structure that separates base/type/depth, dimensions, format/swizzle, tiling, pitches, mip levels, flag/UV/V-plane addresses, and per-generation features like `PRT_EN`, `CORNER_BASED_EN`, and `GMEM_FULL_SURF`.
- Dependencies: imports `adreno_common.xml`, `adreno_pm4.xml`, `a6xx_enums.xml`, and `a8xx_enums.xml`; notably still reuses many A6xx enums (`a6xx_tex_type`, `a6xx_format`, `a6xx_tile_mode`, sampler enums) while taking A8xx-specific swizzle from `a8xx_tex_swiz`.
- Integration role: documents an ABI/layout transition from A6xx descriptors to A8xx memobjs while preserving some shared enum spaces, which is important for code generators and any driver path that emits descriptors across generations.
- Risks: many fields intentionally overlap between single-plane and multiplanar interpretations (`FLAG_*` vs `BASE_U_*`, `BASE_V_*`, `UV_PITCH`, UV offsets); one field name appears misspelled (`MIN_ARRAY_SLIZE_OFFSET`), and comments still indicate uncertainty (`ASO_UNIT` “4KB or 32B ?”), so consumers should treat source text as authoritative but not fully self-explaining.
- Study notes: compare dword-by-dword against `A6XX_TEX_CONST`; A8xx pulls some sampler concerns out, renames pitch/layer concepts, and uses different address alignment (`shr="6"` instead of `shr="5"` in several places).

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a8xx_enums.xml`
- Purpose: A8xx symbolic ID catalog for state types, state locations, clusters, debug bus taps, uSPTP IDs, and A8xx-specific texture swizzles.
- Important symbols/configuration: `a8xx_statetype_id` is extensive and extends A7xx-style state naming with new entries such as descriptor-remap/slice metadata and additional SP/HLSQ spaces; `a8xx_cluster` splits FE into `FE_US` and `FE_S`; `a8xx_debugbus_id` is much larger and explicitly models multiple slices (`GC_S_0/1/2`) and US/S domains; `a8xx_tex_swiz` changes swizzle encoding semantics relative to A6xx.
- Dependencies: imports common Adreno XML; consumed directly by `a8xx_descriptors.xml` for swizzle typing.
- Integration role: encodes A8xx’s wider multi-slice/multi-domain architecture and new state-loader/debug routing contracts, enabling generated definitions to target newer hardware without hardcoded integers.
- Risks: the ID space is highly structured but sparse; names embed topology (`US`, `S`, slice numbers, block instance numbers), so misuse or cross-generation substitution would be easy. `a8xx_tex_swiz` is not value-compatible with `a6xx_tex_swiz`, despite superficially similar names.
- Study notes: this file is best read as an architecture map. The debugbus table especially shows A8xx’s split between unsliced (`US`) and per-slice (`S_n`) subsystems and the much more granular instrumentation exposure.

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/adreno_common.xml`
- Purpose: shared foundational XML for Adreno generations, defining common enums/bitsets and a common `AXXX` register domain used across older cores plus later shared concepts.
- Important symbols/configuration: top-level `chip` enum is the cross-file variant key; reusable enums include compare/stencil/blend/depth/render/swap/MSAA/thread/tessellation/address/line/prefetch/pipe identifiers; bitsets such as `adreno_rb_stencilrefmask`, `adreno_reg_xy`, and `adreno_cp_protect` provide inline packed-field types; the `AXXX` domain describes common CP/register-ring state, interrupts, scratch regs, queue thresholds, and event writeback registers.
- Dependencies: only imports the copyright XML, making this the base dependency for many other files.
- Integration role: this is the shared schema vocabulary layer. Later generation-specific XML import it for common field types (`adreno_compare_func`, `a3xx_msaa_samples`, `a3xx_color_swap`, `chip`) and for cross-generation register descriptions.
- Risks: comments document uncertainty in several areas (`RB_COPY_DEPTH_STENCIL`, `a6xx_tex_prefetch_cmd`, shader instruction buffer behavior), so some symbols are reverse-engineered rather than vendor-specified. The `AXXX` domain is explicitly “common between a2xx and a3xx”, so consumers should not project its scope onto newer blocks without checking imports/usage.
- Study notes: start here when deciphering type references in the generation-specific XML. The `chip` enum plus `variants`/`varset="chip"` in downstream files are the backbone of how one schema describes multiple Adreno families.
