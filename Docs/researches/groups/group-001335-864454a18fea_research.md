## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_gfx10.h`
- Purpose: static clear-state table for GFX10 context registers. The file is pure data: `gfx10_SECT_CONTEXT_def_[1..8]` hold default register values, `gfx10_SECT_CONTEXT_defs` maps each block to a register base offset and element count, and `gfx10_cs_data` exposes the section list.
- Important symbols/config: repeated non-zero defaults define the baseline raster/depth/blend state, e.g. scissor BR values `0x40004000`, scissor TL values with `0x80000000`, `CB_TARGET_MASK`/`CB_SHADER_MASK` as `0xffffffff`, viewport Z max as `0x3f800000`, `PA_CL_CLIP_CNTL = 0x00090000`, `PA_SU_SC_MODE_CNTL = 0x00000004`, `IA_MULTI_VGT_PARAM = 0x000000ff`.
- Dependencies: relies on externally defined `struct cs_extent_def`, `struct cs_section_def`, `SECT_CONTEXT`, and `SECT_NONE`. Register names are only present as comments; the ABI-relevant part is the array ordering plus the base offsets like `0x0000a000` and counts like `215`, `272`, `203`.
- Integration role: this is likely consumed by AMDGPU clear-state/command-stream setup for GFX10 so the driver can restore a known context image without spelling out each register write procedurally.
- Risks: heavily manual/generated data; any off-by-one in extent length, misplaced `HOLE`, or wrong register ordering silently corrupts programming. This header has no include guard, so accidental multiple inclusion in one translation unit would be unsafe.
- Study notes: compare with GFX9/VI/SI to see which state moved generations. GFX10 adds cache-control entries such as `DB_RMI_L2_CACHE_CONTROL` and keeps large color/depth/viewport tables split across multiple extents.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_gfx11.h`
- Purpose: GFX11 successor to the clear-state tables, again exporting `gfx11_SECT_CONTEXT_def_[1..7]`, the extent directory `gfx11_SECT_CONTEXT_defs`, and top-level `gfx11_cs_data`.
- Important symbols/config: visible deltas versus GFX10 include renamed/reserved DB registers, `CP_PIPEID` instead of `CP_RINGID`, new FSR/VRS controls (`PA_SC_FSR_*`, `PA_SC_VRS_*`, `PA_CL_VRS_CNTL`), `CB_FDCC_CONTROL`/`CB_COLORn_FDCC_CONTROL`, `SPI_BARYC_SSAA_CNTL`, scratch base registers, stereo state, and `SX_PS_DOWNCONVERT_CONTROL`. Extent 7 is much larger (`282` entries at `0x0000a2a6`) and folds in state that was split across later extents in older generations.
- Dependencies: same clear-state metadata types and section constants as other headers; guarded by `#ifndef __CLEARSTATE_GFX11_H_`.
- Integration role: generation-specific context-image definition for GFX11. The top-level `gfx11_cs_data` gives a single `SECT_CONTEXT` section terminated by `{ 0, SECT_NONE }`.
- Risks: large sparse regions full of `HOLE` entries make maintenance brittle. Register renames (`CB_DCC_CONTROL` to `CB_FDCC_CONTROL`, `GE_MAX_OUTPUT_PER_SUBGROUP`, new VRS/FSR state) mean copying older tables forward incorrectly would be easy.
- Study notes: the structure is still “array of defaults + extent map”, but GFX11 clearly expands variable-rate shading and framebuffer-compression state. It is useful to diff extent base/count changes against GFX10 when tracing command-stream compatibility.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_gfx12.h`
- Purpose: much smaller GFX12 clear-state definition focused on a handful of context ranges rather than the broad pipeline coverage seen in older files.
- Important symbols/config: six arrays `gfx12_SECT_CONTEXT_def_[1..6]` cover `mmPA_SC_VPORT_*`, `mmPA_CL_PROG_NEAR_CLIP_Z`, `mmPA_RATE_CNTL`, `mmCP_PERFMON_CNTX_CNTL`, cliprect extension regs, HIZ/HIS state, binner timeout/batch limit, and `mmCB_MEM[0..7]_INFO`. Extents start at offsets `0x0000a03e`, `0x0000a0cc`, `0x0000a0d8`, `0x0000a0db`, `0x0000a2e5`, and `0x0000a3c0`.
- Dependencies: same `cs_extent_def`/`cs_section_def` framework; guarded by `__CLEARSTATE_GFX12_H_`.
- Integration role: exposes `gfx12_cs_data` for `SECT_CONTEXT`, but the visible coverage is intentionally narrow compared with GFX9-GFX11. The `mm`-prefixed comments track register naming directly rather than older bare symbolic comments.
- Risks: because this file only lists selected ranges, a caller must pair it with the correct generation-specific programming path; mixing assumptions from older larger tables would be wrong. The compact layout also makes each extent boundary more critical.
- Study notes: the visible GFX12 model looks more modular and less monolithic. The shift toward viewport, clip-rect extension, hierarchical Z/state-cache, and CB memory info is the main generational clue here.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_gfx9.h`
- Purpose: GFX9 clear-state context defaults, laid out as eight data extents plus a section directory.
- Important symbols/config: `gfx9_SECT_CONTEXT_def_[1..8]` cover depth, scissor, clip, viewport, user clip planes, PS input layout, GS/tessellation state, streamout state, AA state, and color-buffer state. Notable defaults include `CB_TARGET_MASK`/`CB_SHADER_MASK = 0xffffffff`, `PA_CL_CLIP_CNTL = 0x00090000`, `PA_SU_SC_MODE_CNTL = 0x4`, `VGT_GS_PER_ES = 0x100`, `VGT_ES_PER_GS = 0x80`, `VGT_GS_PER_VS = 0x2`, `PA_SU_VTX_CNTL = 0x5`.
- Dependencies: uses `struct cs_extent_def` and `struct cs_section_def` with sentinels `{ 0, 0, 0 }` and `{ 0, SECT_NONE }`. No include guard is present.
- Integration role: provides the generation-tagged `gfx9_cs_data` table, so surrounding code can treat clear-state programming as data-driven by generation and section/offset/count triples.
- Risks: extent boundaries differ slightly from later generations, e.g. `def_1` count `212`, `def_2` starts at `0x0000a0d6`, `def_8` count `155`. Those details are ABI-sensitive; drift breaks register alignment. Missing include guard is another maintenance footgun.
- Study notes: GFX9 still has explicit DCC/CMASK/FMASK color programming per MRT and a broad legacy graphics-state image. It is a good baseline for comparing later GFX10/GFX11 additions.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_si.h`
- Purpose: Southern Islands clear-state table using `u32` rather than `unsigned int`, again exporting context extent arrays and a single `si_cs_data` section list.
- Important symbols/config: `si_SECT_CONTEXT_def_[1..7]` encode default state for depth/scissor/viewport/PS inputs/GS/tessellation/streamout/color targets. Compared with later generations, this file includes `VGT_DMA_BASE_HI` and `VGT_DMA_BASE` in extent 3 and `SPI_WAVE_MGMT_1/2` in extent 2, and its sentinels use `NULL` in the extent/section arrays.
- Dependencies: requires `u32`, `struct cs_extent_def`, `struct cs_section_def`, `SECT_CONTEXT`, and `SECT_NONE` from surrounding AMDGPU headers. No include guard is visible.
- Integration role: platform-specific data source for SI register-context initialization. The final directory is `{si_SECT_CONTEXT_defs, SECT_CONTEXT}` followed by `{NULL, SECT_NONE}`.
- Risks: same generated-table fragility as the other clear-state headers. SI/VI/GFX9 are similar enough that cross-copy mistakes are plausible, but the offsets/counts are not identical. Lack of include guard remains a compile-time risk.
- Study notes: use this as the earliest visible template. Many later files preserve the same shape while adding generation-specific fields and high-address extensions.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_vi.h`
- Purpose: Volcanic Islands clear-state defaults; structurally close to `clearstate_si.h` and `clearstate_gfx9.h`, but with VI-specific register coverage and counts.
- Important symbols/config: `vi_SECT_CONTEXT_def_[1..7]` define default depth/scissor/viewport/PS input/GS/tess/streamout/color state. It includes high address coherency bases, `CB_DCC_CONTROL`, and per-MRT DCC base fields. Extent counts are `212`, `274`, `6`, `157`, `2`, `1`, and `233`.
- Dependencies: same clear-state metadata types and constants; no include guard shown.
- Integration role: supplies `vi_cs_data` for the common clear-state consumer. The layout tracks generation-specific register holes and new fields while preserving the same sectioning pattern.
- Risks: VI and SI are visually very similar, so subtle changes such as `TA_BC_BASE_ADDR_HI`, DCC-related entries, or extent lengths can be missed in review. Sparse `HOLE` regions mean comments are the only local mapping aid.
- Study notes: VI looks like the bridge from SI toward GFX9: still broad and table-driven, but with more compression/cache-related fields and 64-bit register address handling.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cyan_skillfish_reg_init.c`
- Purpose: initializes the `adev->reg_offset` table for the Cyan Skillfish platform and sets `adev->gfx.xcc_mask`.
- Important symbols/config: the only function is `cyan_skillfish_reg_base_init(struct amdgpu_device *adev)`. It sets `adev->gfx.xcc_mask = 1`, then loops over `i < MAX_INSTANCE` and assigns per-HWIP base pointers from generated offset tables such as `GC_BASE.instance[i]`, `HDP_BASE.instance[i]`, `MMHUB_BASE.instance[i]`, `NBIO_BASE.instance[i]`, `UVD0_BASE.instance[i]`, `DMU_BASE.instance[i]`, and others.
- Dependencies: includes `amdgpu.h`, `nv.h`, `soc15_common.h`, `soc15_hw_ip.h`, and `cyan_skillfish_ip_offset.h`. It depends on HWIP enums like `GC_HWIP`, `VCN_HWIP`, `DCE_HWIP`, and macros/data objects like `GC_BASE`.
- Integration role: this is platform bring-up glue. Later MMIO helpers can index `adev->reg_offset[hwip][instance]` only after this mapping is installed.
- Risks: the mapping is intentionally incomplete per the comment (“only initialized the blocke needed by driver”), so callers must not assume every IP block is valid. Several entries are aliases rather than dedicated blocks (`SDMA0_HWIP` and `SDMA1_HWIP` both point to `GC_BASE`; `DCE_HWIP` uses `DMU_BASE`; `VCN_HWIP` uses `UVD0_BASE`), which makes wrong-base bugs hard to spot.
- Study notes: there is no validation, no feature probing, and no error path. This is a deterministic table fill for a very specific ASIC family.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cz_ih.c`
- Purpose: implements the Carrizo interrupt handler (IH) IP block: ring setup, enable/disable, read/write pointer handling, interrupt-vector decode, power/reset hooks, and IP block registration.
- Important symbols/config: core routines are `cz_ih_irq_init`, `cz_ih_enable_interrupts`, `cz_ih_disable_interrupts`, `cz_ih_get_wptr`, `cz_ih_decode_iv`, and `cz_ih_set_rptr`. `cz_ih_sw_init` allocates the main IH ring at `64 * 1024` bytes and a software ring at `IH_SW_RING_SIZE`; `cz_ih_ip_funcs`, `cz_ih_funcs`, and `cz_ih_ip_block` publish the implementation into AMDGPU’s IP-block framework.
- Dependencies: uses AMDGPU core types/helpers from `amdgpu.h` and `amdgpu_ih.h`, PCI via `pci_set_master`, register access macros `RREG32`/`WREG32`, bitfield helpers `REG_SET_FIELD`/`REG_GET_FIELD`, and MMIO register definitions from `oss_3_0_1_*` and `bif_5_1_*` headers.
- Integration role: `cz_ih_early_init` adds the IRQ domain and installs `adev->irq.ih_funcs`; `sw_init` and `hw_init` bind the ring buffers and program hardware; suspend/resume map directly to `hw_fini`/`hw_init`. This file is the generation-specific backend behind generic AMDGPU IRQ processing.
- Risks: `cz_ih_decode_iv` assumes a fixed 4-DW legacy IV layout and hardcoded field extraction; format changes would require code changes. Overflow handling intentionally advances `rptr` to `(wptr + 16) & ptr_mask`, dropping overwritten entries to recover. `cz_ih_set_clockgating_state` and `cz_ih_set_powergating_state` are TODO stubs. Error unwinding in `cz_ih_sw_init` is minimal if a later init step fails after an earlier ring was created.
- Study notes: ring pointers are byte offsets, not dword indices; the decoder converts with `ih->rptr >> 2` and advances by `16`. Writeback uses `IH_RB_WPTR_ADDR_LO/HI`; the high address is masked to 8 bits. The MSI path sets `IH_CNTL.RPTR_REARM`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cz_ih.h`
- Purpose: tiny public declaration header for the CZ IH IP block.
- Important symbols/config: exports `extern const struct amdgpu_ip_block_version cz_ih_ip_block;` and wraps it with `#ifndef __CZ_IH_H__`.
- Dependencies: depends on consumers already seeing `struct amdgpu_ip_block_version`; this header itself includes nothing.
- Integration role: lets other AMDGPU source files reference the Carrizo IH block descriptor defined in `cz_ih.c`.
- Risks: minimal; the only real constraint is include ordering, since the struct type must be known before this declaration is used.
- Study notes: this is the narrowest possible platform hook header, keeping the implementation boundary in `cz_ih.c`.
