## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bios.c`
- Purpose: legacy VBIOS parser/executor for Nouveau; initializes `drm->vbios`, parses BIT/BMP BIOS structures, DCB/LVDS/TMDS tables, flat-panel timing data, and decides whether to execute init scripts when the adapter is not already POSTed.
- Important symbols/config: `NVInitVBIOS()`, `nouveau_bios_init()`, `parse_bit_structure()`, `parse_bmp_structure()`, `parse_dcb_table()`, `nouveau_bios_parse_lvds_table()`, `call_lvds_script()`, `run_tmds_table()`, `nouveau_bios_fp_mode()`, `nouveau_bios_embedded_edid()`. The `struct nvbios` fields populated here drive later connector/display decisions.
- Dependencies/integration: depends on `nouveau_drv.h`, `nouveau_bios.h`, register helpers (`NVRead*`, `NVWrite*`, `nvif_rd32/wr32`), encoder/display helpers (`nv04_dfp_bind_head`, `nv_write_tmds`), and `nvkm_bios`/GSP gating. `nouveau_connector.c` later consumes `fp_no_ddc`, panel mode, LVDS depth/dual-link flags, and embedded EDID.
- Risks/study notes: heavily table-layout-dependent and full of generation quirks, magic offsets, and board-specific DCB fixups; many paths return `-ENOSYS`/`-EINVAL` for unknown revisions. Good study path: BMP vs BIT parsing, LVDS script dispatch, DCB fabrication/quirks, then the final `nouveau_bios_init()` execution flow.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bios.h`
- Purpose: public interface and core data model for Nouveau’s legacy BIOS parsing layer.
- Important symbols/config: `ROM16`, `ROM32`, `ROMPTR` helpers; `struct bit_entry`, `struct dcb_table`, `enum nouveau_or`, `enum LVDS_script`, and especially `struct nvbios`, which stores parsed script pointers, TMDS/LVDS/panel state, DCB entries, and legacy BMP data.
- Dependencies/integration: includes NVKM subdevice BIOS/DCB/connector headers; used by BIOS parsing, connector detection, and display setup code.
- Risks/study notes: `struct nvbios` mixes persistent parsed data with runtime state like `execute`, `last_script_invoc`, and `lvds_init_run`; consumers must know which fields are valid only after successful parse/init.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo.c`
- Purpose: main buffer-object/TTM implementation for Nouveau, covering allocation, placement, pinning, mapping, CPU/GPU sync, migration, IO BAR mapping, and move-engine selection.
- Important symbols/config: `nouveau_bo_alloc/init/new`, `nouveau_bo_pin[_locked]`, `nouveau_bo_map/unmap`, `nouveau_bo_validate`, `nouveau_bo_move_init`, `nouveau_bo_move`, `nouveau_ttm_io_mem_reserve`, `nouveau_ttm_fault_reserve_notify`, and `nouveau_bo_driver`. Page-size and tiling decisions are derived from `tile_mode`, `tile_flags`, MMU kinds, compression capability, and GPU family.
- Dependencies/integration: sits between DRM GEM/TTM and Nouveau memory/VMM/channel/fence layers; uses `nouveau_mem`, `nouveau_vma`, `nouveau_channel`, `nvif_mmu/vmm`, and per-generation move helpers in the `nouveau_bo*.c` files.
- Risks/study notes: many generation branches alter semantics for tiling, compression, BAR mapping, and migration. Watch lifetime rules around `dma_resv`, imported GEMs, `no_share` root GEM ownership, and pre-Tesla tile-region programming. Good study path: allocation/page-size selection, placement/pinning, move path, then IO reserve eviction retry logic.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo.h`
- Purpose: BO type definition and exported BO/move API.
- Important symbols/config: `struct nouveau_bo` embeds `ttm_buffer_object`, placement arrays, kmap state, GPU offset, VMA list, tiling/compression fields (`page`, `kind`, `comp`, `zeta`, `mode`), and tile-region tracking. Also exports move-engine init/exec prototypes for multiple hardware classes.
- Dependencies/integration: consumed by GEM, TTM, DMA, framebuffer, channel, and move-engine code. Inline helpers like `nouveau_bo()`, `nouveau_bo_fini()`, and `nvbo_kmap_obj_iovirtual()` are common entry points.
- Risks/study notes: bitfields encode HW-facing memory layout state; changing these without updating move/map logic would be unsafe. The `NVBO_*` register-style macros are thin wrappers over mapped BO access.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo0039.c`
- Purpose: NV04-class M2MF copy engine support for BO migration.
- Important symbols/config: `nv04_bo_move_m2mf()` emits `NV039` methods to copy page-sized lines between source/destination DMA contexts; `nv04_bo_move_init()` binds the object and notify DMA.
- Dependencies/integration: selected from `nouveau_bo_move_init()` for class `0x0039`; uses push macros from `nouveau_dma.h` and channel VRAM/TT context handles.
- Risks/study notes: strictly 32-bit offsets and page-looped copies; old hardware assumptions are baked in. Useful baseline for understanding how later move helpers evolve.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo5039.c`
- Purpose: NV50-class M2MF move helper with support for tiled/blocklinear memory.
- Important symbols/config: `nv50_bo_move_m2mf()` programs `NV5039` source/destination layouts, block size/origin, 64-bit offsets, and chunked copies up to 4 MiB; `nv50_bo_move_init()` binds notify and VRAM DMA contexts.
- Dependencies/integration: relies on `nouveau_mem(old_reg)->vma[]` temporary mappings prepared by higher-level move code and on `mem->kind` to decide tiled vs pitch layout.
- Risks/study notes: assumes temporary VMM mappings already exist and uses old resource’s `vma[0]/vma[1]` for both sides; failures in prep/cleanup can strand mapping state.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo74c1.c`
- Purpose: NV84 “CRYPT” copy-path helper used as a BO move engine.
- Important symbols/config: `nv84_bo_move_exec()` writes a compact register sequence (`NV74C1`, raw offsets `0x0304`..`0x0318`) using the prepared source/destination VMAs.
- Dependencies/integration: chosen by `nouveau_bo_move_init()` when class `0x74c1` is available; depends on `nouveau_mem(old_reg)->vma[]` and push helpers.
- Risks/study notes: minimal abstraction and raw method offsets make this ABI-sensitive; comments indicate this is used as a copy engine despite class naming.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo85b5.c`
- Purpose: NVA3-era page-loop copy helper.
- Important symbols/config: `nva3_bo_move_copy()` emits `NV85B5` commands in batches of up to 8191 pages, setting 64-bit src/dst addresses and page-sized line geometry, then triggers with raw method `0x0300 = 0x00000110`.
- Dependencies/integration: selected from `nouveau_bo_move_init()` for class `0x85b5`; consumes temporary VMA addresses from move prep.
- Risks/study notes: comment explicitly says class compatibility with NVIDIA’s naming is still not cleaned up; method values are hard-coded and should be treated as HW ABI.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo9039.c`
- Purpose: NVC0/Fermi M2MF move helper using class `NV9039`.
- Important symbols/config: `nvc0_bo_move_m2mf()` emits 64-bit src/dst offsets, pitch geometry, and `LAUNCH_DMA` flags for pitch-to-pitch copies; `nvc0_bo_move_init()` only sets the object.
- Dependencies/integration: selected for class `0x9039`; depends on the generic move path to create source/destination VMA mappings.
- Risks/study notes: still page-loop-based and pitch-only; no tiled handling here, unlike `NV5039`. Watch the fixed `COMPLETION_TYPE`/`INTERRUPT_TYPE` settings if debugging hangs.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo90b5.c`
- Purpose: NVC0/Kepler “COPY” engine helper for BO migration.
- Important symbols/config: `nvc0_bo_move_copy()` is structurally similar to `nva3_bo_move_copy()` but uses `NV90B5` and `PUSH_NVIM` for launch, batching up to 8191 pages.
- Dependencies/integration: chosen by `nouveau_bo_move_init()` for `0x90b5/0x90b8` style engines; relies on prepared VMAs and common push infrastructure.
- Risks/study notes: comments again note class/API mismatch with NVIDIA naming; implementation is intentionally thin and hardware-specific.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_boa0b5.c`
- Purpose: NVE0+ copy engine helper using `NVA0B5`.
- Important symbols/config: `nve0_bo_move_copy()` emits a single multi-line DMA launch with explicit `LAUNCH_DMA` bitfields for pitch layout, virtual addressing, flush, and non-pipelined transfer; `nve0_bo_move_init()` binds the object with raw `0x0000`.
- Dependencies/integration: preferred by `nouveau_bo_move_init()` for many newer COPY/GRCE classes (`0xa0b5` through `0xcab5` table entries).
- Risks/study notes: unlike older helpers, this does not manually page-loop; it depends on hardware multi-line support and the `PFN_UP(new_reg->size)` line count fitting device limits.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_chan.c`
- Purpose: channel lifecycle management: allocate push buffers, create channel/userd/ctxdma objects, initialize DMA submission state, attach fence contexts, and handle channel kill/idle flows.
- Important symbols/config: module param `nouveau_vram_pushbuf`; core functions `nouveau_channel_new`, `nouveau_channel_del`, `nouveau_channel_idle`, `nouveau_channels_init`, plus internal `nouveau_channel_prep/ctor/init`, `nouveau_channel_wait/kick`, and kill event handler. Host class selection spans NV03 through Blackwell GPFIFO classes.
- Dependencies/integration: central glue between CLI/device/VMM objects, BO allocation (`nouveau_bo_new_map[_gpu]`), DMA submission (`nouveau_dma.h`), fence management, SVMM join/part, and NVIF channel constructors (`nvif_chan506f/906f/c36f_ctor`).
- Risks/study notes: many family-dependent object-creation rules: push buffer backing, ctxdma necessity, sema BO only on Fermi+, USERD in separate VRAM memory on Volta+, and different runlist/channel accounting. Study in order: `nouveau_channel_prep()`, then `ctor()`, then `init()`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_chan.h`
- Purpose: channel structure and exported channel APIs.
- Important symbols/config: `struct nouveau_channel` captures `nvif_chan`, CLI/VMM, userd memory/object, runlist/chid/inst/token, VRAM/GART/NVSW objects, push buffer state, fence pointer, DMA ring bookkeeping, sema BO/VMA, kill event, and killed flag.
- Dependencies/integration: shared by DMA, BO move, fence, and client setup code. Exported APIs are `nouveau_channel_new/del/idle/kill` and channel enumeration helpers.
- Risks/study notes: this is a mixed software/HW submission object; fields like `user_get`, `user_put`, `push.addr`, and `dma.*` are tightly coupled to ring management in `nouveau_dma.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_connector.c`
- Purpose: DRM connector implementation for detection, EDID acquisition, property handling, mode enumeration/validation, HPD/DP IRQ processing, AUX transfer wiring, and connector object creation.
- Important symbols/config: module params `tv_disable`, `ignorelid`, `duallink`, `hdmimhz`; property handlers `nouveau_conn_atomic_{get,set}_property`, detect paths `nouveau_connector_detect()` and `_detect_lvds()`, mode path `nouveau_connector_get_modes()`/`_mode_valid()`, and constructor `nouveau_connector_create()`.
- Dependencies/integration: consumes BIOS-derived LVDS/TMDS data, encoder/I2C/DP helpers, runtime PM, ACPI lid/EDID, switcheroo DDC, NVIF connector events, and display property objects created in `nouveau_display.c`.
- Risks/study notes: connector behavior is highly cross-layer: DCB type decides detection path, BIOS flags decide LVDS fallback strategy, and DP/eDP require AUX+CEC+IRQ handling. Good study path: detection flow, native-mode/depth selection, mode validation, then creation/event hookup.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_connector.h`
- Purpose: connector-side types, property-state model, helper APIs, and backlight stubs.
- Important symbols/config: `struct nouveau_conn_atom` stores atomic/non-atomic connector properties for dithering, scaling/underscan, and procamp; enum values are intentionally encoded to match NV50/GF119 hardware register values. `struct nouveau_connector` adds NVIF connector/events, DP AUX, detected encoder, EDID/native mode, and embedded non-atomic property state.
- Dependencies/integration: used by connector/display/encoder code and DP/backlight helpers. `nouveau_conn_atom()` and `nouveau_connector()` are key accessors.
- Risks/study notes: the “same struct for atomic and legacy paths” design simplifies property code but means non-atomic modeset code still depends on atomic-style state layout.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_crtc.h`
- Purpose: CRTC object definition used by display code.
- Important symbols/config: `struct nouveau_crtc` embeds `drm_crtc`, NVIF head/vblank event, cached DPMS/cursor/LUT/fb state, and function pointers for save/restore and cursor operations.
- Dependencies/integration: referenced by display scanout/vblank code, connector association helpers, and generation-specific display backends.
- Risks/study notes: header only; behavior is supplied elsewhere. The cached `fb`/`cursor` state suggests older display backends directly program offsets and cursor visibility.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_debugfs.c`
- Purpose: debugfs support exposing VBIOS image, strap register, pstate control, and GPU virtual address info.
- Important symbols/config: `nouveau_debugfs_vbios_image`, `nouveau_debugfs_strap_peek`, `nouveau_debugfs_pstate_get/set`, `nouveau_debugfs_gpuva`, `nouveau_drm_debugfs_init`, `nouveau_debugfs_init/fini`, and global module-level root init/fini.
- Dependencies/integration: depends on runtime PM, NVIF control methods (`NVIF_CONTROL_PSTATE_*`), DRM debugfs helpers, UVMM region tracking, and `drm->vbios`.
- Risks/study notes: `vbios.rom` emits raw bytes through `seq_printf("%c")`; pstate writes are privileged debug controls and runtime-PM-sensitive. GPUVA dumping walks live client lists under locks.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_debugfs.h`
- Purpose: debugfs declarations with `CONFIG_DEBUG_FS` gating.
- Important symbols/config: `struct nouveau_debugfs { struct nvif_object ctrl; }`, accessor `nouveau_debugfs()`, init/fini declarations, and stubbed no-op versions when debugfs is disabled.
- Dependencies/integration: included by core driver code that wants optional debugfs support without heavy `#ifdef` noise.
- Risks/study notes: only the `ctrl` object is persisted here; all file wiring lives in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_display.c`
- Purpose: top-level display/KMS glue: mode config setup, framebuffer validation/creation, vblank/scanoutpos hooks, hotplug work, ACPI probe handling, display init/fini/suspend/resume, and dumb-buffer creation.
- Important symbols/config: `nouveau_framebuffer_new()`, `nouveau_display_create/init/fini/destroy`, `nouveau_display_hpd_work`, `nouveau_display_vblank_enable/disable`, `nouveau_display_scanoutpos()`, `nouveau_display_dumb_create()`. Property creation builds underscan/dithering/procamp enums/ranges by display generation.
- Dependencies/integration: depends on DRM KMS helpers, NVIF display/head methods, format modifiers/tile helpers, connector HPD state, and generation-specific backends `nv04_display_create` / `nv50_display_create`.
- Risks/study notes: framebuffer validation is ABI-relevant because it enforces modifier/tile compatibility and plane bounds against BO size. Hotplug handling mixes runtime PM, epoch counters, MST exclusion, and deferred work. Study path: framebuffer path, property creation, HPD work, then create/init lifecycle.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_display.h`
- Purpose: display-layer public interface and `struct nouveau_display`.
- Important symbols/config: `struct nouveau_display` holds backend callbacks, NVIF display object, DRM property handles, suspend atomic state, and supported format modifiers. Exported APIs cover lifecycle, vblank, scanoutpos, dumb-create, HDMI mode set, framebuffer layout decode, and framebuffer creation.
- Dependencies/integration: shared by connector/KMS code and backend implementations.
- Risks/study notes: the header makes clear that backend-specific display objects sit behind a common front-end, but does not expose backend internals.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dma.c`
- Purpose: low-level DMA ring space management for legacy push-buffer submission.
- Important symbols/config: `READ_GET()` reads/validates the hardware GET pointer and detects timeouts; `nouveau_dma_wait()` waits for ring space, handles wraparound, emits jump-back commands, and avoids GET/PUT races around the skip area.
- Dependencies/integration: tightly coupled to `struct nouveau_channel` fields and macros from `nouveau_dma.h`; used by `RING_SPACE()` in push submission paths.
- Risks/study notes: the skip-area logic is the key subtlety: it exists to avoid a hardware race when jumping to the current PUT offset. Misunderstanding this logic would easily introduce lockups or false idle detection.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dma.h`
- Purpose: DMA push-buffer helpers, constants, and ring macros.
- Important symbols/config: `NOUVEAU_DMA_SKIPS`, `NV50_DMA_PUSH_MAX_LENGTH`, `NV50_DMA_IB_MAX`, DMA object handles (`NvDmaFB`, `NvDmaTT`, etc.), and the core macros/helpers `RING_SPACE()`, `OUT_RING()`, `WRITE_PUT`, `FIRE_RING()`, `WIND_RING()`.
- Dependencies/integration: used by channel init, legacy DMA submission, and BO move helpers. `WRITE_PUT` writes through the channel’s user object and depends on push-buffer BO mapping.
- Risks/study notes: these macros directly encode submission ordering requirements (`mb()`, readback before PUT write). They are performance-critical and hardware-semantics-sensitive, not generic queue helpers.
