## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_tcon_top.c`
Purpose: component driver for Allwinner TCON TOP, managing shared display-routing registers and exposing gate clocks to the clock framework.

- Important symbols: `sun8i_tcon_top_set_hdmi_src()` selects HDMI input TCON 2/3 via `TCON_TOP_GATE_SRC_REG`; `sun8i_tcon_top_de_config()` routes DE mixer 0/1 to TCON 0..3 via `TCON_TOP_PORT_SEL_REG`; `sun8i_tcon_top_bind()` allocates state, deasserts reset, enables bus clock, clears routing registers, registers output gates, and installs an OF clock provider.
- Configuration/data: per-compatible `sun8i_tcon_top_quirks` toggles optional `tcon-tv1` and `dsi` clock outputs; exported `sun8i_tcon_top_of_table` is also used by other sun4i DRM code to recognize TCON TOP nodes.
- Dependencies: Linux component framework, reset/clk APIs, DT clock naming (`clock-names`, `clock-output-names`), MMIO `readl/writel`, bitfield helpers.
- Integration role: sits between display engine/TCON users and hardware mux/gate registers; other drivers call exported helpers instead of programming routing directly.
- Risks/study notes: runtime validation is strict on device-node identity and index ranges; register writes are serialized with `reg_lock` because multiple gates share one register; bind path clears registers unconditionally, which is intentional for known bad defaults but may matter when studying boot-time handoff.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_tcon_top.h`
Purpose: register map and shared state for the sun8i TCON TOP driver.

- Important symbols: register offsets/masks for port select and gate/source control, `CLK_NUM` fixed at 3, `struct sun8i_tcon_top` holding bus clock, reset, register base, onecell clock data, and spinlock.
- Dependencies: clk provider framework, reset API, spinlocks, MMIO types.
- Integration role: consumed by `sun8i_tcon_top.c` and potentially other sun4i DRM code through exported helper declarations and OF match table declaration.
- Risks/study notes: `CLK_NUM` stays 3 even when some clocks are absent, so callers rely on `ERR_PTR`/NULL handling rather than dynamic sizing; register field definitions are ABI-relevant because all routing helpers use them directly.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_ui_layer.c`
Purpose: DRM plane implementation for UI layers on the sun8i mixer, covering format checks, attribute programming, optional scaling, and DMA buffer setup.

- Important symbols: `sun8i_ui_layer_atomic_check()` rejects YUV formats and constrains scaling based on `cfg->scaler_mask`; `sun8i_ui_layer_update_attributes()` sets alpha mode, hardware format, and enable bit; `sun8i_ui_layer_update_coord()` programs sizes and chooses UI scaler vs VI scaler on `DE33`; `sun8i_ui_layer_update_buffer()` writes pitch and base address.
- Dependencies: DRM atomic helpers, DMA GEM framebuffer helpers, mixer format translation via `sun8i_mixer_drm_format_to_hw()`, UI/VI scaler helpers, regmap register access.
- Integration role: one DRM universal plane per UI channel, initialized by `sun8i_ui_layer_init_one()`, with alpha and zpos properties exposed to userspace.
- Risks/study notes: update path only writes low 32 bits of DMA address; scaling decision treats fractional source offsets (`hphase/vphase`) as scaler activation triggers; for `DE33`, UI content reuses VI scaler setup path, so cross-reading `sun8i_vi_scaler*` is necessary.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_ui_layer.h`
Purpose: UI-layer register definitions and constructor prototype.

- Important symbols: per-layer register macros for attribute/size/coord/pitch/address, overlay size register, alpha/format field masks, and alpha mode constants.
- Dependencies: DRM plane types and mixer register layout assumptions.
- Integration role: shared hardware description for UI plane programming in `sun8i_ui_layer.c`.
- Risks/study notes: `COORD` and bottom-address macros exist here but are not used in the visible implementation, which is useful when checking whether positioning or interlaced paths are handled elsewhere.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_ui_scaler.c`
Purpose: programs the UI scaler hardware and its filter coefficients.

- Important symbols: `lan2coefftab16[]` holds 16-tap coefficient presets; `sun8i_ui_scaler_base()` computes scaler block address from mixer generation and channel layout; `sun8i_ui_scaler_coef_index()` maps scale factor to one of the preset tables; `sun8i_ui_scaler_setup()` writes size, step, phase, and horizontal coefficients; `sun8i_ui_scaler_enable()` toggles enable and coeff-ready bits.
- Dependencies: `sun8i_ui_scaler.h`, `sun8i_vi_scaler.h` for DE2/DE3 base constants, regmap writes, `sun8i_layer` config fields.
- Integration role: called by UI layer update code when scaling or subpixel phase handling is required.
- Risks/study notes: only horizontal coefficient RAM is written here; phase/scale inputs are assumed to originate from DRM’s 16.16 fixed-point space and are shifted to 20 fractional bits, so unit mismatches would silently distort output.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_ui_scaler.h`
Purpose: UI scaler register layout, fixed-point parameters, and public setup/enable API.

- Important symbols: DE2/DE3 UI scaler unit sizes, scale bounds, fractional widths, coefficient count, `SUN8I_UI_SCALER_SIZE()`, GSU register offsets, control bits.
- Dependencies: mixer header for `sun8i_layer` and SoC generation enums.
- Integration role: shared contract for UI scaler users and implementation.
- Risks/study notes: comments explicitly assume DRM-standard 16 fractional bits on inputs; `SCALE_MAX` is hardware-facing, not a userspace API limit by itself.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_vi_layer.c`
Purpose: DRM plane implementation for video-input layers, including RGB/YUV format handling, scaling, coarse downscaling heuristics, CSC triggering, and multi-plane buffer programming.

- Important symbols: `sun8i_vi_layer_update_attributes()` sets format, RGB/YUV mode, alpha for DE3+, and optional FCC global alpha; `sun8i_vi_layer_update_coord()` aligns source rectangles to chroma subsampling, decides scaler use, computes coarse scaling factors (`hn/hm/vn/vm`) from clock-derived capability, and writes DS registers; `sun8i_vi_layer_update_buffer()` programs per-plane pitch and address; `sun8i_vi_layer_atomic_check()` validates formats and scaling bounds.
- Dependencies: DRM atomic helpers, DMA GEM helpers, `sun4i_crtc` to reach mixer clock, CSC helper `sun8i_csc_config()`, VI scaler helper, mixer format conversion.
- Integration role: backs video planes that accept YUV and richer format sets than UI layers; `sun8i_vi_layer_init_one()` also exposes alpha/zpos/color-encoding/range properties.
- Risks/study notes: scaling ability heuristic depends on `clk_get_rate(mixer->mod_clk)` and assumes 80% VI-scaler efficiency; subsampled formats force scaler enable even without resize; only low 32 bits of DMA addresses are written.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_vi_layer.h`
Purpose: VI-layer register definitions and plane constructor prototype.

- Important symbols: per-layer attr/size/coord/pitch/address macros, overlay size and coarse downscaling registers, FCC global alpha register, RGB mode and alpha field definitions, downscale packing helpers `DS_N`/`DS_M`.
- Dependencies: DRM plane types, generic `GENMASK/BIT` macros from kernel includes.
- Integration role: hardware contract for `sun8i_vi_layer.c`.
- Risks/study notes: DE3-only alpha bits and DE2 FCC alpha handling coexist in the same header, so SoC generation checks in the C file are essential to avoid programming invalid fields.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_vi_scaler.c`
Purpose: VI scaler programming, including large coefficient tables for luma/chroma filters and format-aware phase handling.

- Important symbols: multiple static coefficient tables (`lan3coefftab32_*`, `lan2coefftab32`, `bicubic*`) for RGB vs subsampled YUV cases; `sun8i_vi_scaler_base()` selects DE2/DE3/DE33 register region; `sun8i_vi_scaler_set_coeff()` writes luma/chroma horizontal and vertical coefficient RAM; `sun8i_vi_scaler_setup()` writes size, step, phase, chroma input geometry, optional DE3 scale mode, and programs coefficients.
- Dependencies: `sun8i_vi_scaler.h`, regmap, DRM format metadata (`hsub`, `vsub`), mixer generation info in `layer->cfg`.
- Integration role: shared scaler backend for VI layers and DE33 UI layers.
- Risks/study notes: comment notes BSP-derived chroma phase math for 4:2:0 with no deeper rationale; coefficient selection currently uses `hstep` for both horizontal and vertical table index selection, which is visible behavior to inspect when reviewing vertical-quality assumptions.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_vi_scaler.h`
Purpose: VI scaler register map, fixed-point constants, and exported setup/enable API.

- Important symbols: base/unit sizes for DE2/DE3/DE33, scale/phase fractional widths, coefficient count 32, register offsets for luma/chroma geometry and coefficient RAM, DE3 scale mode constants.
- Dependencies: DRM FourCC types and mixer header.
- Integration role: shared between VI-layer code and VI-scaler implementation.
- Risks/study notes: header exposes extra DE3 edge-directed scaling threshold macros, but the visible implementation only uses `SUN50I_SCALER_VSU_SCALE_MODE`; remaining knobs may be unused or handled elsewhere.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sunxi_engine.h`
Purpose: common abstraction for sunXi display engines.

- Important symbols: `struct sunxi_engine_ops` callback set for atomic begin/check, commit, layer creation, color correction, vblank quirk, and mode set; `struct sunxi_engine` carrying ops, OF node, regmap, ID, and list linkage; inline wrappers dispatch optional ops safely.
- Dependencies: forward-declared DRM types, regmap/device-tree ownership outside this header.
- Integration role: lets common sun4i DRM code drive multiple engine implementations through a uniform interface.
- Risks/study notes: `layers_init` is documented as mandatory and wrappers return `-ENOSYS` if absent; most other callbacks are optional, so behavior depends heavily on per-engine implementations not shown here.

## `sources/bpf-next/drivers/gpu/drm/sysfb/Kconfig`
Purpose: Kconfig menu for generic “system framebuffer” DRM drivers.

- Important symbols/config: helper symbol `DRM_SYSFB_HELPER`; frontend drivers `DRM_COREBOOTDRM`, `DRM_EFIDRM`, `DRM_OFDRM`, `DRM_SIMPLEDRM`, `DRM_VESADRM`; each selects `APERTURE_HELPERS`, `DRM_CLIENT_SELECTION`, GEM/KMS helpers, and usually `DRM_SYSFB_HELPER`.
- Dependencies: architecture/firmware gates such as `MMU`, `EFI`, `OF`, `X86`, `GOOGLE_FRAMEBUFFER_COREBOOT`, `SYSFB`.
- Integration role: controls which sysfb-backed platform DRM shims are built and which shared helpers become available.
- Risks/study notes: `EFIDRM` and `VESADRM` are mutually constrained against `SYSFB_SIMPLEFB` unless `COMPILE_TEST`; this matters when studying platform-driver takeover order.

## `sources/bpf-next/drivers/gpu/drm/sysfb/Makefile`
Purpose: build wiring for sysfb helper objects and per-firmware DRM drivers.

- Important symbols/config: `drm_sysfb_helper-y` aggregates `drm_sysfb.o` and `drm_sysfb_modeset.o`, optionally `drm_sysfb_screen_info.o`; module object selection follows Kconfig symbols.
- Dependencies: `CONFIG_SCREEN_INFO` and per-driver config symbols.
- Integration role: produces a reusable helper object plus standalone drivers for coreboot/EFI/OF/simplefb/VESA.
- Risks/study notes: `drm_sysfb_screen_info.o` is conditionally compiled, so any caller using its APIs must be protected by `#if defined(CONFIG_SCREEN_INFO)` as done in the header.

## `sources/bpf-next/drivers/gpu/drm/sysfb/corebootdrm.c`
Purpose: DRM driver that exposes a coreboot-provided linear framebuffer as a simple atomic KMS device.

- Important symbols: parser helpers validate `lb_framebuffer` format, size, pitch, address, and orientation; `struct corebootdrm_device` embeds `drm_sysfb_device` plus single-plane pipeline objects; `corebootdrm_mode_config_init()` builds fixed-mode primary-plane/CRTC/encoder/connector stack using sysfb helper macros; `corebootdrm_probe()` validates firmware data, acquires aperture/memory, maps WC framebuffer memory, registers DRM device, and starts a client.
- Dependencies: coreboot table types, aperture helpers, sysfb helper library, DRM shmem/fbdev helpers, platform resources.
- Integration role: one of several thin firmware-framebuffer wrappers built on `drm_sysfb_device`.
- Risks/study notes: framebuffer memory-region acquisition failure is downgraded to warning and probing continues with the raw resource; only one fixed mode is exposed, so all mode validation is intentionally narrow.

## `sources/bpf-next/drivers/gpu/drm/sysfb/drm_sysfb.c`
Purpose: small exported helper library for validating integer properties and mapping firmware pixel descriptions to DRM formats.

- Important symbols: `drm_sysfb_get_validated_int()`, `drm_sysfb_get_validated_int0()`, `drm_sysfb_get_format()`.
- Dependencies: DRM logging, `pixel_format_equal()`, `drm_format_info()`.
- Integration role: shared input-sanitization layer used by several sysfb frontends.
- Risks/study notes: helpers return plain negative errno/int values, not ERR_PTRs, so callers mix integer and pointer error conventions carefully.

## `sources/bpf-next/drivers/gpu/drm/sysfb/drm_sysfb_helper.h`
Purpose: central public header for sysfb DRM helpers, defining shared device/state structures, helper APIs, and macroized DRM function tables.

- Important symbols: `struct drm_sysfb_device`, `struct drm_sysfb_plane_state`, `struct drm_sysfb_crtc_state`; plane/CRTC/connector/mode-config helper prototypes; convenience macro bundles such as `DRM_SYSFB_PLANE_FUNCS` and `DRM_SYSFB_CRTC_HELPER_FUNCS`.
- Dependencies: DRM core headers, `iosys_map`, `video/pixel_format.h`, optional `screen_info`.
- Integration role: every sysfb frontend uses this header to instantiate a uniform single-plane KMS stack on top of firmware memory.
- Risks/study notes: macros hide substantial behavior; when tracing a driver, expand them mentally into the helper functions implemented in `drm_sysfb_modeset.c`.

## `sources/bpf-next/drivers/gpu/drm/sysfb/drm_sysfb_modeset.c`
Purpose: shared modesetting implementation for sysfb frontends, including fixed-mode generation, format-list construction, shadow-plane access, blit/conversion, damage handling, and CRTC state management.

- Important symbols: `drm_sysfb_mode()` creates a 60 Hz fixed mode with 96-DPI fallback sizing; `drm_sysfb_build_fourcc_list()` normalizes native formats and appends emulated `XRGB8888`; `drm_sysfb_plane_helper_begin_fb_access()/atomic_check()/atomic_update()/atomic_disable()` handle shadow-buffer setup, conversion choice, damage-based blits into firmware scanout, and black fill on disable; CRTC helpers validate fixed mode and gamma-LUT length.
- Dependencies: DRM atomic/shadow-plane helpers, DRM format-conversion helpers, EDID helpers, `iosys_map`.
- Integration role: this is the core reusable implementation that makes `corebootdrm`, `efidrm`, `ofdrm`, `simpledrm`, and `vesadrm` small wrappers.
- Risks/study notes: conversion support is intentionally narrow, mostly centered on `XRGB8888` as the emulated source; if no blit path exists, atomic begin fails; damage clips are applied against `plane_state->dst`, so fixed-mode, non-scaling assumptions are built in.

## `sources/bpf-next/drivers/gpu/drm/sysfb/drm_sysfb_screen_info.c`
Purpose: helper functions for parsing legacy `screen_info` framebuffer descriptions.

- Important symbols: `drm_sysfb_get_width_si()`, `drm_sysfb_get_height_si()`, `drm_sysfb_get_memory_si()`, `drm_sysfb_get_stride_si()`, `drm_sysfb_get_visible_size_si()`, plus internal `drm_sysfb_get_validated_size0()`.
- Dependencies: `screen_info_resources()`, DRM format pitch helpers, page alignment.
- Integration role: shared by EFI and VESA sysfb frontends.
- Risks/study notes: visible size is page-aligned `height * stride`, not simply pixel-area bytes; helper returns NULL for missing memory resource and negative ints for invalid geometry, so caller error paths differ by API.

## `sources/bpf-next/drivers/gpu/drm/sysfb/efidrm.c`
Purpose: DRM wrapper for EFI framebuffer devices, using `screen_info` plus EFI memory attributes to choose a safe mapping method.

- Important symbols: `efidrm_get_format_si()` maps `screen_info` pixel format to DRM formats; `efidrm_get_mem_flags()` intersects EFI memory attributes with preferred mappings; `efidrm_device_create()` validates geometry, optionally attaches EDID, acquires aperture, chooses WC/UC/WT/WB mapping path, and builds the fixed KMS pipeline.
- Dependencies: EFI memmap helpers, sysfb helpers, screen_info/sysfb platform data, DRM shmem/fbdev helpers.
- Integration role: firmware framebuffer takeover path for EFI systems without native DRM yet.
- Risks/study notes: mapping strategy changes between `ioremap*` and `memremap` depending on EFI attributes; failure to get a request_mem_region is only warned, not fatal, mirroring other sysfb drivers.

## `sources/bpf-next/drivers/gpu/drm/sysfb/ofdrm.c`
Purpose: Open Firmware display-node DRM wrapper with optional hardware palette/gamma programming for several legacy adapters.

- Important symbols: display parsing helpers for width/height/depth/linebytes/address/EDID/endianness/model detection; `enum ofdrm_model` and `ofdrm_device_funcs` choose palette mapping/write routines for Mach64, Rage, Radeon, GXT2000, Avivo, and QEMU VGA; `ofdrm_device_create()` locates framebuffer memory heuristically from OF resources, maps framebuffer and optional colormap, configures `drm_sysfb_device`, and builds fixed KMS objects; `ofdrm_crtc_helper_atomic_flush()` reloads hardware LUTs on color-management changes.
- Dependencies: OF and optional PCI helpers, sysfb helper library, DRM color-management APIs, device-tree address/resource parsing.
- Integration role: most featureful sysfb frontend here, because it can drive palette/gamma hardware instead of only copying pixels.
- Risks/study notes: framebuffer-base discovery is explicitly heuristic; `ofdrm_find_fb_resource()` loop condition uses `pdev->num_resources` while incrementing `i`, so reading it requires noticing termination relies on `platform_get_resource()` returning NULL; gamma support exists only when a colormap block is found.

## `sources/bpf-next/drivers/gpu/drm/sysfb/simpledrm.c`
Purpose: generic DRM driver for `simple-framebuffer` nodes or platform data, with extra logic to keep firmware-enabled clocks, regulators, and power domains active.

- Important symbols: parsing helpers for OF/platform-data width/height/stride/format and optional reserved-memory; `simpledrm_device_init_clocks()`, `_init_regulators()`, and `_attach_genpd()` preserve boot firmware dependencies for the display engine; `simpledrm_device_create()` validates framebuffer settings, acquires memory via reserved RAM or MMIO resource, maps it, then builds the standard fixed KMS pipeline.
- Dependencies: sysfb helpers, OF clk/regulator/genpd APIs, reserved memory, simplefb platform data, DRM shmem/fbdev helpers.
- Integration role: the generic fallback DRM frontend for device-tree-described preinitialized framebuffers.
- Risks/study notes: support code is intentionally best-effort except for `-EPROBE_DEFER`; reserved-memory `memory-region` takes precedence over `reg`; panel physical size is optional and only influences generated mode dimensions.

## `sources/bpf-next/drivers/gpu/drm/sysfb/vesadrm.c`
Purpose: VESA framebuffer DRM wrapper with special handling for indexed/paletted modes and legacy hardware palette programming.

- Important symbols: `vesadrm_get_format_si()` maps `screen_info` formats including `DRM_FORMAT_C8`; device state carries either VGA DAC or x86_32 protected-mode interface palette writer; `vesadrm_primary_plane_helper_atomic_check()` rewrites CRTC output format to `RGB332` when emulating XRGB8888 on C8 hardware and marks color management dirty; `vesadrm_crtc_helper_atomic_flush()` reloads palette/gamma tables after format or LUT changes; `vesadrm_device_create()` builds the fixed KMS stack and enables gamma/palette support when hardware writes are possible.
- Dependencies: sysfb helpers, VESA/screen_info helpers, VGA I/O, optional x86_32 VESA PMI.
- Integration role: firmware fallback for VBE systems, with more palette logic than the other sysfb drivers.
- Risks/study notes: indexed-mode emulation is stateful because the hardware palette is repurposed; if non-VGA hardware lacks a writable palette, indexed colors may be wrong and only a warning is emitted.

## `sources/bpf-next/drivers/gpu/drm/tegra/Kconfig`
Purpose: Kconfig entry for the Tegra DRM subsystem.

- Important symbols/config: `DRM_TEGRA` main tristate selects display bridge, DP/HDMI/MIPI, client-selection, fbdev DMA helpers, HOST1X, interconnect, IOMMU IOVA, and optional audio/CEC pieces; suboptions `DRM_TEGRA_DEBUG` and `DRM_TEGRA_STAGING`.
- Dependencies: Tegra arch or `COMPILE_TEST`, `COMMON_CLK`, `DRM`, `OF`, plus `STAGING` for the HOST1X userspace interface.
- Integration role: build-time feature gate for the Tegra DRM module and its optional debug/staging behavior.
- Risks/study notes: many selects pull in cross-subsystem dependencies, so config deltas can materially change probe surface even without touching source files.

## `sources/bpf-next/drivers/gpu/drm/tegra/Makefile`
Purpose: object list for the Tegra DRM module.

- Important symbols/config: `ccflags-$(CONFIG_DRM_TEGRA_DEBUG) += -DDEBUG`; `tegra-drm-y` includes core DRM/uAPI/submit/GEM/display/output blocks plus engines like `gr2d`, `gr3d`, `vic`, `nvdec`, `nvjpg`, `riscv`; `fbdev.o` is conditional on `CONFIG_DRM_FBDEV_EMULATION`.
- Dependencies: `CONFIG_DRM_TEGRA`, `CONFIG_DRM_TEGRA_DEBUG`, `CONFIG_DRM_FBDEV_EMULATION`.
- Integration role: defines module composition and shows that Tegra DRM spans both display and accelerator-facing components inside one `tegra-drm.o`.
- Risks/study notes: source layout suggests broad subsystem scope; when studying linkage or init ordering, this file is the quickest index of major translation units.
