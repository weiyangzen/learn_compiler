## `sources/bpf-next/drivers/gpu/drm/armada/armada_hw.h`
- Purpose: MMIO register map and bitfield definitions for the Armada LCD/SPU display block; this is the hardware contract used by Armada plane/CRTC code.
- Important symbols: register offsets like `LCD_SPU_DMA_CTRL0`, `LCD_SPU_DMA_CTRL1`, `LCD_SPU_SRAM_PARA1`, timing registers, IRQ registers, and format/control encodings such as `CFG_DMA_FMT(x)`, `CFG_GRA_FMT(x)`, `CFG_CKMODE(x)`, `CFG_CSC_*`, `CKMODE_*`.
- Dependencies/integration: consumed by `armada_plane.c` and `armada_overlay.c` when building queued register writes; relies on generic kernel `BIT()` macro for some fields.
- Risks/study notes: many names are reused across unrelated registers (`CFG_*` is very overloaded), so call sites must pair masks with the correct register. Comment explicitly notes some registers are written from IRQ context, so concurrent register programming rules matter.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_ioctlP.h`
- Purpose: private ioctl prototype header for Armada GEM ioctls.
- Important symbols: `ARMADA_IOCTL_PROTO(name)` macro expands to `armada_<name>_ioctl(...)` declarations for `gem_create`, `gem_mmap`, `gem_pwrite`.
- Dependencies/integration: depends on DRM core types `struct drm_device` and `struct drm_file`; included by Armada sources that need ioctl declarations.
- Risks/study notes: header only exposes declarations, so behavior and ABI details are elsewhere. The trailing `P` in the filename suggests “private/internal” rather than UAPI.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_overlay.c`
- Purpose: implements the DRM overlay plane for Armada, including atomic state handling, property plumbing, and register programming for YUV/RGB video overlays.
- Important symbols: `struct armada_overlay_state`, atomic hooks `armada_drm_overlay_plane_atomic_update/disable`, legacy update shim `armada_overlay_plane_update`, property handlers `armada_overlay_set_property/get_property`, supported formats in `armada_ovl_formats`, and color-key property creation.
- Dependencies/integration: builds on `armada_plane_state` from `armada_plane.h`, MMIO definitions from `armada_hw.h`, DRM atomic helpers, and Armada-specific helpers like `armada_reg_queue_*`, `drm_fb_to_armada_fb()`, `drm_to_armada_crtc()`.
- Risks: register writes are heavily conditional on old/new state diffs; missed conditions can cause stale hardware state. Color-key state is split across three component registers plus `DMA_CTRL1` and optionally `ADV_REG`, so property-to-hardware mapping is easy to regress.
- Study notes: `armada_csc()` forces full-range RGB output even for limited-range YUV input because overlay output is blended with full-range graphics. Packed YUV odd-pixel source offsets toggle `CFG_SWAPUV`, an important hardware quirk.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_plane.c`
- Purpose: shared plane math plus primary plane implementation for Armada.
- Important symbols: `armada_drm_plane_calc()` computes per-plane DMA addresses/pitches, `armada_drm_plane_atomic_check()` precalculates source/destination packed fields and interlace handling, and primary-plane atomic update/disable functions program graphics registers.
- Dependencies/integration: uses DRM atomic helpers, framebuffer format metadata, and Armada register queue helpers. The computed state fields are consumed later through macros from `armada_plane.h`.
- Risks: interlaced mode handling rejects odd destination Y coordinates and halves vertical geometry; mistakes here would corrupt field addressing. `drm_fb_to_armada_fb(new_state->fb)->fmt > CFG_420` is a hidden palette/power-down decision encoded as a numeric format comparison.
- Study notes: source/destination geometry is cached into packed `u32` fields during `atomic_check`, so the update path is mostly a diff-and-emit pass.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_plane.h`
- Purpose: internal state carrier for Armada planes and access macros for precomputed geometry/address fields.
- Important symbols: `struct armada_plane_state` with `src_hw`, `dst_yx`, `dst_hw`, `addrs[2][3]`, `pitches[3]`, `interlace`; convenience macros like `armada_addr(state,f,p)`.
- Dependencies/integration: shared by primary and overlay plane code; wraps DRM’s `struct drm_plane_state`.
- Risks/study notes: declarations include `armada_drm_plane_cleanup_fb()` and `armada_plane_destroy_state()` but those definitions are not visible here, so ownership/lifetime details are split elsewhere. The macros assume `state` is an Armada plane state, so misuse on a foreign plane state would be unsafe.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_trace.c`
- Purpose: emits tracepoint definitions for Armada trace events.
- Important symbols: `CREATE_TRACE_POINTS` before including `armada_trace.h`.
- Dependencies/integration: standard Linux tracepoint pattern; built once to instantiate the trace events declared in the header.
- Risks/study notes: guarded by `#ifndef __CHECKER__`, so static-analysis/sparse paths intentionally skip tracepoint generation.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_trace.h`
- Purpose: tracepoint declarations for Armada IRQs and overlay plane activity.
- Important symbols: `TRACE_EVENT(armada_drm_irq)`, `TRACE_EVENT(armada_ovl_plane_update)`, `TRACE_EVENT(armada_ovl_plane_work)`, plus `TRACE_INCLUDE_PATH ../../drivers/gpu/drm/armada`.
- Dependencies/integration: used by Armada runtime paths such as `armada_overlay_plane_update`; depends on Linux tracepoint infrastructure and forward declarations of DRM object types.
- Risks/study notes: trace payloads use raw pointers rather than stable object IDs, which is fine for kernel tracing but less friendly for post-processing. `TRACE_INCLUDE_PATH` is build-path-sensitive and must match source layout.

## `sources/bpf-next/drivers/gpu/drm/aspeed/Kconfig`
- Purpose: Kconfig entry for the platform ASPEED BMC display controller driver.
- Important symbols/config: `config DRM_ASPEED_GFX`, depends on `DRM && OF && MMU`, gates real builds on `ARCH_ASPEED` unless `COMPILE_TEST`, and selects DMA/CMA/DRM helper infrastructure.
- Dependencies/integration: pulls in DMA GEM helpers and `MFD_SYSCON`, matching the driver’s use of reserved memory, DMA scanout, and SCU regmap access.
- Risks/study notes: the help text scopes support to AST2500 “GFX”, but source files include AST2400/2600-compatible config tables; the visible text is narrower than the code.

## `sources/bpf-next/drivers/gpu/drm/aspeed/Makefile`
- Purpose: build list for the ASPEED GFX DRM driver.
- Important symbols/config: `aspeed_gfx-y := aspeed_gfx_drv.o aspeed_gfx_crtc.o aspeed_gfx_out.o`, `obj-$(CONFIG_DRM_ASPEED_GFX) += aspeed_gfx.o`.
- Dependencies/integration: confirms the driver is intentionally minimal: core platform driver, simple display pipe/CRTC logic, and connector output.
- Risks/study notes: no extra helper objects means most logic is centralized in a few files, which simplifies audit but concentrates responsibilities.

## `sources/bpf-next/drivers/gpu/drm/aspeed/aspeed_gfx.h`
- Purpose: private header for the ASPEED platform DRM driver, defining device state plus register offsets/bitfields.
- Important symbols: `struct aspeed_gfx`, register offsets like `CRT_CTRL1`, `CRT_HORIZ0`, `CRT_ADDR`, and control macros such as `CRT_CTRL_COLOR_MASK`, `CRT_CTRL_VERTICAL_INTR_EN`, `CRT_DISP_OFFSET(x)`.
- Dependencies/integration: used across the ASPEED driver trio; embeds `drm_simple_display_pipe` and a single connector, indicating a simple KMS topology.
- Risks/study notes: the header mixes SoC-independent structure definitions with raw hardware register encodings. Misspelling `throd_val` mirrors hardware “threshold” naming and appears throughout the implementation.

## `sources/bpf-next/drivers/gpu/drm/aspeed/aspeed_gfx_crtc.c`
- Purpose: implements the ASPEED simple display pipe: mode programming, framebuffer base updates, and vblank enable/disable.
- Important symbols: `aspeed_gfx_set_pixel_fmt()`, `aspeed_gfx_crtc_mode_set_nofb()`, pipe callbacks in `aspeed_gfx_funcs`, and supported formats `XRGB8888`/`RGB565`.
- Dependencies/integration: depends on DMA GEM framebuffer helpers (`drm_fb_dma_get_gem_obj`) and `drm_simple_kms_helper`; register programming uses definitions from `aspeed_gfx.h`.
- Risks: only two pixel formats are supported; unsupported formats fail in `aspeed_gfx_set_pixel_fmt()`. `pipe_update` manually handles pending vblank events before programming `CRT_ADDR`, so ordering bugs would show up as event delivery issues.
- Study notes: mode timing is derived directly from `adjusted_mode`, but pixel clock changes are disabled under `#if 0`, so the driver assumes a fixed clock environment.

## `sources/bpf-next/drivers/gpu/drm/aspeed/aspeed_gfx_drv.c`
- Purpose: platform driver entry point for ASPEED GFX: probe/load, IRQ setup, mode-config init, sysfs attributes, and DRM registration.
- Important symbols: per-SoC `aspeed_gfx_config` tables, `aspeed_gfx_load()`, `aspeed_gfx_irq_handler()`, `aspeed_gfx_probe/remove/shutdown()`, and sysfs attributes `dac_mux`/`vga_pw`.
- Dependencies/integration: integrates platform resources, reset/clock control, SCU regmap, reserved memory, DMA mask setup, DRM fbdev DMA helpers, and the simple display pipe/output constructors.
- Risks: cleanup is asymmetric in visible code: `clk_prepare_enable()` and `reset_control_deassert()` are not visibly undone in `unload/remove`. `dac_mux_store()` returns `0` on regmap update failure instead of an error code, which can hide sysfs write failures.
- Study notes: mode limits are fixed to `800x600`, matching the output helper’s no-EDID mode population.

## `sources/bpf-next/drivers/gpu/drm/aspeed/aspeed_gfx_out.c`
- Purpose: creates the single connector for the ASPEED GFX driver.
- Important symbols: `aspeed_gfx_get_modes()` returns synthetic modes up to `800x600`; connector funcs are standard atomic helper wrappers.
- Dependencies/integration: paired with the simple display pipe in `aspeed_gfx_crtc.c`; no EDID/I2C path is present.
- Risks/study notes: connector type is `DRM_MODE_CONNECTOR_Unknown` and polling is disabled, so this is a very static output model. `dpms` is assigned directly, reflecting older DRM connector fields.

## `sources/bpf-next/drivers/gpu/drm/ast/Kconfig`
- Purpose: Kconfig for the PCI AST server-chip DRM driver.
- Important symbols/config: `config DRM_AST`, depends on `DRM && PCI`, selects shmem GEM helpers, KMS helper, and software I2C support.
- Dependencies/integration: aligns with the driver’s use of shmem primary scanout and bit-banged DDC in `ast_ddc.c`.
- Risks/study notes: help text still calls the driver experimental and warns about coexistence with legacy modesetting userspace expectations.

## `sources/bpf-next/drivers/gpu/drm/ast/Makefile`
- Purpose: build manifest for the AST PCI DRM driver.
- Important symbols/config: aggregates generation-specific bring-up files (`ast_2000.o` ... `ast_2600.o`) plus cursor, DDC, DP, mode, memory, VBIOS, and output helpers.
- Dependencies/integration: the object list makes clear this driver is split by silicon generation for POST/init and by functional block for runtime KMS.
- Risks/study notes: generation code is separate but shares many cross-file helpers declared in `ast_drv.h`, so behavior depends on correct dispatch in `ast_drv.c`.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_2000.c`
- Purpose: AST2000/Gen1-specific POST, default extended-register init, DCLK table, TX detection, and device creation.
- Important symbols: `ast_2000_set_def_ext_reg()`, `ast_post_chip_2000()`, `ast_2000_dclk_table`, `ast_2000_detect_tx_chip()`, `ast_2000_device_create()`.
- Dependencies/integration: uses low-level indexed VGA register helpers from `ast_drv.h`, POST helpers from `ast_post.h`, and generic AST memory/mode init.
- Risks: POST contains busy waits with no timeout while polling readiness registers. TX-chip detection on non-POST paths infers SIL164 from DVO-enabled state, which is heuristic.
- Study notes: the device-create path follows the common template: allocate `ast_device`, initialize chip traits, optionally POST, then `ast_mm_init()` and `ast_mode_config_init()`.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_2100.c`
- Purpose: Gen2/Gen3 POST and DRAM calibration logic for AST2100/2150-class chips, plus widescreen capability detection and device creation.
- Important symbols: `ast_2100_get_dram_layout_p2a()`, large DRAM init tables, CBR calibration helpers (`cbrscan_ast2150`, `cbrdlli_ast2150`), `ast_post_chip_2100()`, widescreen probes `__ast_2100_detect_wsxga_p()` and `__ast_2100_detect_wuxga()`.
- Dependencies/integration: reuses `ast_2000_set_def_ext_reg()`, `ast_2000_dclk_table`, and generic memory/mode setup.
- Risks: calibration code is hardware-timing-sensitive and loop-heavy; many retry paths jump back to labels until thresholds are met. The visible widescreen helpers return `true` when certain capability bits are *not* set, so the semantics are inverted and worth careful rereading.
- Study notes: `ast_2100_device_create()` still uses the AST2000 pixel clock table, showing clock programming is shared across several generations.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_2200.c`
- Purpose: thin generation wrapper for AST2200 device setup and widescreen capability detection.
- Important symbols: `ast_2200_detect_widescreen()`, `ast_2200_device_create()`, `ast_2200_device_quirks`.
- Dependencies/integration: leans on shared Gen2 helpers from `ast_2100.c` and common initialization routines.
- Risks/study notes: almost all behavior is inherited; differences are primarily quirk thresholds and the rule that AST2200 implies `support_fullhd` once WSXGA+ support is detected.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_2300.c`
- Purpose: Gen4 POST/DRAM training, default register setup, TX detection, widescreen detection, and device creation.
- Important symbols: `ast_2300_set_def_ext_reg()`, `struct ast2300_dram_param`, extensive DDR2/DDR3 init/calibration helpers, `ast_post_chip_2300()`, `ast_2300_detect_tx_chip()`, `ast_2300_device_create()`.
- Dependencies/integration: relies on shared `mmc_test*` helpers from unseen POST code, reserves optional DP501 firmware buffer by mapping VRAM beyond visible framebuffer space, and calls `ast_init_3rdtx()` after POST.
- Risks: extremely hardware-specific training code with many retries, magic constants, and register side effects; difficult to modify safely. `ast_2300_detect_tx_chip()` allocates backup storage for DP501 firmware opportunistically and falls through to DP501 TX selection.
- Study notes: this is the first generation where transmitter detection branches to embedded DP/firmware-backed outputs, not just analog or SIL164.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_2400.c`
- Purpose: Gen5 wrapper around common AST2300-era runtime init with adjusted quirks and widescreen policy.
- Important symbols: `ast_2400_detect_widescreen()`, `ast_2400_device_create()`.
- Dependencies/integration: reuses `ast_2300_detect_tx_chip()`, generic POST path, VRAM mapping for reserved firmware buffer, and common mode init.
- Risks/study notes: behavior is intentionally small-delta relative to Gen4; main visible differences are chip identification consequences and quirk thresholds.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_2500.c`
- Purpose: Gen6 POST and DRAM bring-up for AST2500/2510, with separate DDR3/DDR4 timing tables, AHB patching, DCLK table, widescreen detection, and device creation.
- Important symbols: `ast2500_ddr3_1600_timing_table`, `ast2500_ddr4_1600_timing_table`, `ast_2500_patch_ahb()`, `ddr3_init_2500()`, `ddr4_init_2500()`, `ast_dram_init_2500()`, `ast_post_chip_2500()`, `ast_2500_dclk_table`.
- Dependencies/integration: dispatched from `ast_drv.c` both during detection patch-up and during full POST; uses generic memory/mode init and AST2300 TX detection.
- Risks: DRAM init has nested training/retry flows and watchdog/USB side effects; this is fragile silicon-bringup code. `ast_dram_init_2500()` hard-retries up to five times and only logs failure later, so early probe diagnosis can be opaque.
- Study notes: visible quirk addition `crtc_hsync_precatch_needed` is later consumed in `ast_mode.c` for timing programming.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_2600.c`
- Purpose: Gen7-specific POST shortcut and device creation for AST2600-class chips.
- Important symbols: `ast_2600_post()`, `ast_2600_detect_widescreen()`, `ast_2600_device_create()`, `ast_2600_device_quirks`.
- Dependencies/integration: uses `ast_2300_set_def_ext_reg()` and ASTDP-specific `ast_dp_launch()` when the TX chip is `AST_TX_ASTDP`.
- Risks/study notes: ASTDP systems always force `ast_post_gpu()` even if `need_post` is false, which is a meaningful generation-specific rule. Quirks add both hsync precatch and add-4 workarounds.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_cursor.c`
- Purpose: hardware cursor plane implementation, including VRAM layout, ARGB8888/ARGB4444 conversion, checksum/signature writing, and cursor register updates.
- Important symbols: `ast_cursor_vram_offset()`, `ast_cursor_calculate_checksum()`, `ast_set_cursor_image()`, `ast_set_cursor_location()`, cursor plane helper funcs, and `ast_cursor_plane_init()`.
- Dependencies/integration: sits on top of generic AST plane infrastructure from `ast_mode.c`; uses DRM shadow-plane helpers, damage tracking, and format-conversion helpers.
- Risks: cursor image path assumes a hardware-specific signature block immediately after pixel data; corruption there could break HWC pickup. Negative cursor coordinates are encoded via hotspot-style offsets rather than negative positions.
- Study notes: if GEM CPU access fails, the code intentionally draws a white square cursor as a fallback diagnostic rather than failing silently.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_ddc.c`
- Purpose: bit-banged DDC/I2C adapter for monitor probing over AST indexed VGA registers.
- Important symbols: `struct ast_ddc`, `ast_ddc_algo_bit_data_{setsda,setscl,getsda,getscl}`, transfer lock hooks, and `ast_ddc_create()`.
- Dependencies/integration: uses `i2c-algo-bit`, DRM-managed allocation, and the driver-wide `modeset_lock` to serialize register access against modesets.
- Risks: low-level GPIO polling loops use large fixed iteration counts and may spin for a while on broken hardware. The line-sampling logic waits for stable repeated reads, which helps debounce but can mask edge timing issues.
- Study notes: the adapter is fully software-driven; no hardware I2C engine is exposed in visible code.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_ddc.h`
- Purpose: forward declaration header for AST DDC support.
- Important symbols: `ast_ddc_create(struct ast_device *ast)`.
- Dependencies/integration: lightweight interface consumed by output code elsewhere.
- Risks/study notes: no policy or state is exposed here; all implementation details stay private to `ast_ddc.c`.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_dp.c`
- Purpose: ASPEED embedded DisplayPort (`ASTDP`) output support: mode-index mapping, EDID reads via indexed registers, link/PHY control, and DRM encoder/connector objects.
- Important symbols: `ast_astdp_mode_index_table`, `ast_dp_launch()`, `ast_astdp_read_edid_block()`, `ast_dp_set_phy_sleep()`, `ast_dp_link_training()`, `ast_astdp_encoder_helper_atomic_*`, `ast_astdp_output_init()`.
- Dependencies/integration: depends on AST VBIOS mode state for refresh-rate indexing, on `modeset_lock` for serialized EDID access, and on AST indexed register helpers for MCU/DP controls.
- Risks: `ast_astdp_connector_helper_detect_ctx()` computes `status` correctly but returns `connector_status_connected` unconditionally in visible code, which looks like a likely bug. EDID support is limited to block 0; extension blocks are explicitly unsupported.
- Study notes: mode validation is table-driven by exact `hdisplay`/`vdisplay`, so refresh/flags are effectively ignored except for later mode-index adjustment.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_dp501.c`
- Purpose: support for the external DP501 DisplayPort transmitter and its firmware-backed EDID/output control path.
- Important symbols: firmware loader `ast_load_dp501_microcode()`, command/ack protocol helpers (`send_ack`, `wait_ack`, `ast_write_cmd`, `ast_write_data`), firmware backup/launch (`ast_backup_fw`, `ast_launch_m68k`), connection/EDID reads, and `ast_dp501_output_init()`.
- Dependencies/integration: tied closely to `ast_2300_detect_tx_chip()` and reserved VRAM firmware buffer mapping; uses either P2A MMIO or mapped VRAM shadow depending on config mode.
- Risks: hand-rolled mailbox protocol with retries and register polling is error-prone. `ast_dp512_read_edid_block()` returns `true` on success even though the function type is `int`; that happens to be `1`, not `0`.
- Study notes: `ast_init_3rdtx()` chooses between DVO, DP501 firmware, and analog routing based on scratch-register TX type, making this file part of both bring-up and runtime connector support.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_drv.c`
- Purpose: top-level PCI DRM driver for AST: device enabling, MMIO/VGA access enablement, chip/config-mode detection, generation dispatch, registration, and PM hooks.
- Important symbols: `ast_device_init()`, `__ast_device_set_tx_chip()`, `ast_detect_chip()`, `ast_pci_probe()`, suspend/resume helpers, and `ast_driver`.
- Dependencies/integration: bridges PCI resources to the generation-specific constructors and later PM paths call back into `ast_post_gpu()` and mode-config resume helpers.
- Risks: chip/config detection mixes DT, P2A availability, VGA-only state, and revision decoding; mistakes here would send hardware down the wrong generation path. `ast_enable_mmio()` installs a devm cleanup that re-enables standard VGA decode, so lifetime assumptions around ioregs matter.
- Study notes: only PCI IDs `0x2000` and `0x2010` are matched, but later revision decoding fans out into newer AST generations.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_drv.h`
- Purpose: central private header defining AST device structures, enums, register-access helpers, quirk flags, output topology, and public intra-driver prototypes.
- Important symbols: `enum ast_chip`, `enum ast_tx_chip`, `struct ast_device`, `struct ast_device_quirks`, `struct ast_plane`, `struct ast_cursor_plane`, `struct ast_crtc_state`, register accessors like `ast_get_index_reg_mask()`, and ASTDP/DP501 constants.
- Dependencies/integration: nearly every AST source depends on this header; it is the internal ABI between generation-specific POST code, mode setting, cursor, and output blocks.
- Risks/study notes: many inline helpers directly manipulate MMIO and indexed VGA ports, so callers must already have established the right access mode and locking discipline. The union of output substructures implies only one active output flavor per device.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_mm.c`
- Purpose: discovers usable VRAM size and maps framebuffer memory with write-combining.
- Important symbols: `ast_get_vram_size()` reads indexed registers `0xaa` and `0x99`; `ast_mm_init()` reserves WC memtype, maps BAR0, and stores `vram`, `vram_base`, `vram_size`.
- Dependencies/integration: used early by every generation-specific device-create path before mode setup; later plane code uses the mapped VRAM directly.
- Risks/study notes: reserved-video-memory subtraction is based on scratch bits, so cursor/firmware buffer consumers depend on this being correct. The memtype reservation is best-effort and non-fatal, so performance may vary by platform.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_mode.c`
- Purpose: core AST KMS implementation: primary plane, CRTC programming, gamma/palette loading, mode validation, damage-based VRAM updates, and mode-config assembly.
- Important symbols: `ast_plane_init()`, `ast_primary_plane_*` helpers, `ast_crtc_helper_*`, register programming helpers (`ast_set_std_reg`, `ast_set_crtc_reg`, `ast_set_dclk_reg`, `ast_set_start_address_crt1`), and `ast_mode_config_init()`.
- Dependencies/integration: ties together AST quirks, VBIOS tables (`ast_tables.h`, `ast_vbios.h`), shmem shadow-plane helpers, cursor plane init, and output init selected by `ast->tx_chip`.
- Risks: runtime scanout uses shadow-buffer copies into VRAM; correctness depends on pitch/offset limits and damage handling. Several hardware workarounds are keyed off quirk flags and VBIOS mode flags, so generation mismatches can surface as timing bugs rather than obvious failures.
- Study notes: gamma LUT doubles as palette in `DRM_FORMAT_C8`, and primary plane format changes force a color-management reload. `ast_mode_config_helper_atomic_commit_tail()` serializes the entire commit tail with `modeset_lock` to avoid register races with connector mode probing.
