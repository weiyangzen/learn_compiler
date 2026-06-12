# Chunk Research: chunk_37dfdb6472ce_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`  
Line range: 14865-17378

## Scope

This chunk is a generated AMD GC 11.5.0 shift/mask header slice. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks. There are no functions, structs, storage definitions, runtime branches, or direct register accesses in this range.

The chunk starts inside the `GDS_OA_VMID4` register, containing only its two mask definitions, then covers the rest of the GDS OA VMID mask series, GDS/GWS reset and context-switch fields, a `gc_rasdec` signature block, and a large `gc_gfxdec0` context-register block. It ends inside `SPI_PS_INPUT_CNTL_30`, after only its first three shift constants.

## APIs And Register Macro Surface

The exported API is the macro namespace consumed by AMDGPU register helpers and generated register programming tables:

- `REGISTER__FIELD__SHIFT` defines the bit offset for a hardware register field.
- `REGISTER__FIELD_MASK` defines the pre-shifted bit mask for that field.
- `// addressBlock:` comments group generated hardware blocks but do not compile into symbols.

Major macro groups in this chunk:

- Lines 14865-14921: tail of `GDS_OA_VMID4` plus complete `GDS_OA_VMID5` through `GDS_OA_VMID15`, each exposing a 16-bit OA mask field and upper unused bits.
- Lines 14922-15185: GDS/GWS control and status fields, including `GDS_GWS_RESET0` resource reset bits 0-31, `GDS_GWS_RESET1` resource reset bits 32-63, indexed `GDS_GWS_RESOURCE_RESET` reset/resource-id fields, compute max wave id, OA reset masks/reset trigger fields, CS/GFX context-switch status/counters, PS/GS context-switch counters, and `GDS_MEMORY_CLEAN` start/finish fields.
- Lines 15188-15251: `gc_rasdec` RAS signature controls and 32-bit signature fields for SX, DB, PA, SC, SPI, CB, and BCI blocks.
- Lines 15254-15577: depth-buffer and memory-surface fields: `DB_RENDER_CONTROL`, `DB_COUNT_CONTROL`, depth view, render override controls, HTILE/depth/stencil base and size registers, depth bounds/clear values, `DB_Z_INFO`, `DB_STENCIL_INFO`, reserved DB registers, VRS center locations, high address parts, and `DB_RMI_L2_CACHE_CONTROL`.
- Lines 15578-15601: texture/buffer/coherency destination base-address fields, including `TA_BC_BASE_ADDR`, high address parts, and `COHER_DEST_BASE*`.
- Lines 15602-16073: PA/SC rasterization viewport and scissor fields: window offset/scissor, cliprects, edge rules, hardware screen offsets, target and shader masks, generic scissor, 16 viewport scissor rectangles, 16 viewport Z min/max pairs, raster config, screen extent, and tile steering override.
- Lines 16074-16167: context metadata and VRS/cache controls, including `CP_PERFMON_CNTX_CNTL`, pipe/ring/VMID, context reserved registers, VRS override, VRS feedback/rate base and size, VRS rate cache policy controls, multi-primitive index reset, and `CB_RMI_GL2_CACHE_CONTROL`.
- Lines 16168-16236: color/depth blend and stencil controls, including RGBA blend constants, `CB_FDCC_CONTROL`, coverage output, `DB_STENCIL_CONTROL`, and front/back stencil ref/read/write masks.
- Lines 16237-16596: 16 full viewport transform groups (`PA_CL_VPORT_{X,Y,Z}{SCALE,OFFSET}` for viewports 0-15), six user clip planes (`PA_CL_UCP_0_*` through `PA_CL_UCP_5_*`), program near clip Z, and `PA_RATE_CNTL`.
- Lines 16605-17378: pixel shader input control registers. `SPI_PS_INPUT_CNTL_0` through `_19` include `PT_SPRITE_TEX` and `PT_SPRITE_TEX_ATTR1`; `_20` through `_29` omit those fields and use a shorter repeated layout. `_30` starts at line 17375 but this chunk includes only `OFFSET`, `DEFAULT_VAL`, and `FLAT_SHADE` shifts.

Representative field layouts:

- `DB_RENDER_CONTROL`: clear/copy/resummarize/decompress enables, compression disable bits, copy sample/centroid, pixel-shader invoke disable, OREO/export-order controls, and max tiles per wave.
- `DB_RENDER_OVERRIDE` and `DB_RENDER_OVERRIDE2`: forced HiZ/HiS behavior, fast Z/stencil disable controls, read/dirty/valid forcing, z-range/stencil result preservation, hierarchical-kill controls, z/stencil function overrides, and partial-squad controls.
- `DB_Z_INFO` and `DB_STENCIL_INFO`: format, sample count or stencil format, swizzle mode, fault behavior, residency/iterate flags, expclear support, read size, tile enable/disable, and Z range precision.
- `PA_SC_RASTER_CONFIG`: RB, PKR, SC, and SE map/select fields used by raster backend mapping.
- `SPI_PS_INPUT_CNTL_*`: PS interpolator attribute offset/default/flat-shade/primitive-attribute/duplication/FP16/default-valid controls, with early slots also carrying point-sprite texture fields.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is external:

1. Driver code includes this generated header along with the matching GC 11.5.0 register offset header.
2. Register helper macros or packet-building code combine offset symbols with these shift/mask constants.
3. Hardware-facing code performs read/modify/write, direct writes, field extraction, or polling using the resulting values.

The macro order follows generated hardware-register order. Repeated arrays such as GDS VMID masks, GWS reset bits, viewport scissors, viewport transforms, viewport Z ranges, clip planes, and PS input controls are declarative register layouts; loop structure and sequencing are not present here.

## State Model

The chunk describes hardware-visible state fields rather than software-owned state.

GDS state includes ordered-append VMID masks, GWS resource reset bits, compute maximum wave ID, OA pipeline reset masks, context-switch read/write counters and statuses, and a memory clean start/finish handshake. These fields are likely touched by command processor, queue setup, reset, and context-switch paths outside this header.

RAS state is represented as an enable bit, an input bus mask, and raw 32-bit signatures for several graphics subblocks. The header does not define how signatures are sampled, compared, cleared, or reported.

DB/CB state covers depth/stencil/color render control, compression and expclear behavior, z/stencil surface layout and base addresses, cache policies, blend constants, coverage output, stencil operations, and stencil reference/mask values. These are context registers programmed by graphics command streams or driver setup paths.

PA/SC/CL state covers screen/window/generic/viewport scissors, cliprect rules, edge rules, viewport Z bounds, raster backend mapping, tile steering, VRS override and VRS rate image/cache state, viewport scale/offset transforms, user clip planes, and near-clip/rate controls.

Context metadata state includes CP perfmon context control, pipe/ring/VMID selection fields, and reserved context registers. The field names expose the storage layout but not ownership or scheduling rules.

SPI PS input state maps pixel shader input attribute slots to offsets and interpolation/default behavior. Slots 0-19 have point-sprite texture fields visible in this chunk; slots 20-29 do not. Slot 30 is incomplete at this chunk boundary.

## Dependencies

This fragment has no local include directives or code dependencies inside the line range. Its practical dependencies are external:

- The surrounding `gc_11_5_0_sh_mask.h` include guard and the earlier/later macro definitions in the same generated file.
- The matching GC 11.5.0 register offset/address header, which provides the actual `reg...` or `mm...` register addresses paired with these field names.
- AMDGPU register helper macros such as field-setting/extraction helpers that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Hardware register metadata or specifications for reset values, access types, side effects, enum meanings, and write ordering. This shift/mask file encodes bit layout only.
- Runtime AMDGPU GC/GFX, CP, RAS, and graphics pipeline code that decides when these context and status fields are programmed, read, or polled.

The repository search shows `gc_11_5_0_sh_mask.h` included by `gfxhub_v11_5_0.c`, and older-generation files contain similarly named fields used by GFX setup code. Direct consumers for this exact slice are not visible in the chunk itself.

## Risks And Fragility

- Boundary incompleteness: line 14865 starts after the `GDS_OA_VMID4` shifts, so this chunk only contains the `GDS_OA_VMID4` masks. Lines after 17378 contain the rest of `SPI_PS_INPUT_CNTL_30`.
- These are generated hardware constants. A wrong mask or shift compiles cleanly but can silently target the wrong field, corrupt adjacent fields, or break a hardware sequence.
- Many fields have access semantics that the names only hint at. `*_RESET`, `*_START`, `*_FINISH`, `*_STATUS`, `*_CLEAN`, and context-switch counter fields may require write-one-to-clear, polling, ordering, or privilege rules not represented here.
- `*_MASK_MASK` names are valid for fields whose hardware field is named `MASK`; scripts must distinguish the field name from the generated `_MASK` suffix.
- High-bit masks use `L`-suffixed constants such as `0x80000000L` and full-width `0xFFFFFFFFL`; consumers should use existing AMD helper patterns to avoid signedness or width issues.
- Repeated numbered groups are easy to mis-index. Examples include GWS resources 0-63, VMIDs 4-15 in this chunk, viewport scissors and transforms 0-15, clip planes 0-5, and PS input controls 0-30.
- The PS input-control layout changes after slot 19 in this chunk: slots 0-19 include point-sprite fields while slots 20-29 do not. Code generation or validation that assumes one uniform schema for all slots can be wrong.
- Cache-policy and compression-control fields in DB/CB/VRS blocks can affect correctness and performance; this header does not document valid combinations.

## Unresolved Cross-Chunk References

- Lines before 14865 contain the beginning of the GDS OA VMID series, including `GDS_OA_VMID0` through `GDS_OA_VMID4` shifts and earlier masks.
- Lines before 14865 also contain the address-block context for the GDS block; this chunk starts after that block has already been introduced.
- Lines after 17378 contain the remaining shifts and masks for `SPI_PS_INPUT_CNTL_30` and likely subsequent PS input-control registers or later SPI/graphics context fields.
- Register offsets, base indices, reset values, access permissions, field enum values, and side-effect semantics are outside this `*_sh_mask.h` slice and must be resolved from companion generated headers, hardware documentation, and AMDGPU implementation code.
- Runtime call paths that program these fields are not present here. Sequencing and synchronization described in this report are inferred from field names and AMD generated-register conventions, not from code in the chunk.
