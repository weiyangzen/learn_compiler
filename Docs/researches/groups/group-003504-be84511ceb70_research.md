## `sources/bpf-next/drivers/video/fbdev/uvesafb.c`
- Purpose: VBE 2.0+ framebuffer driver that delegates BIOS calls to a userspace helper (`v86d`) over the connector netlink API, then exposes a normal `fbdev` device.
- Important symbols/configuration: `uvesafb_cn_callback()` handles helper replies; `uvesafb_exec()` serializes a VBE task into `struct cn_msg`; `uvesafb_vbe_*` covers VBE info/mode/EDID/state operations; `uvesafb_ops` wires fbdev callbacks; module params include `scroll`, `mtrr`, `blank`, `nocrtc`, `noedid`, `vram_remap`, `vram_total`, `maxclk/maxhf/maxvf`, `mode_option`, `vbemode`, `v86d`.
- Dependencies: fbdev core, connector/netlink, `video/uvesafb.h` VBE task ABI, `video/edid.h`, platform device/driver plumbing, x86 VGA/PMI helpers on relevant builds, and an external `/sbin/v86d` userspace binary.
- Integration role: This is the dynamic VBE path compared with plain `vesafb`: it can switch modes after boot, query EDID, save/restore VBE state, expose sysfs attributes (`vbe_version`, `vbe_modes`, OEM strings, `nocrtc`), and optionally use PMI/VGA hardware paths for palette/panning/blanking.
- Risks: Task slot management is global and only partly serialized (`seq` is function-static, slot table is mutex-protected but request sequencing is not obviously fully concurrency-safe); timeouts return boolean-style failure from `wait_for_completion_timeout()` rather than a richer errno; helper path updates via sysfs store raw input into `v86d_path`; many flows depend on userspace helper correctness and timely replies.
- Study notes: The main control path is `uvesafb_probe()` -> `uvesafb_vbe_init()` -> `uvesafb_vbe_init_mode()` -> `uvesafb_init_info()` -> `uvesafb_set_par()`. For behavior, study `uvesafb_exec()` first, then `uvesafb_vbe_getinfo/getmodes/getmonspecs`, then fb callbacks (`check_var`, `set_par`, palette, blank, open/release).

## `sources/bpf-next/drivers/video/fbdev/valkyriefb.c`
- Purpose: Legacy PowerMac/Mac Valkyrie framebuffer driver that programs the display controller directly for selected Apple video modes and color depths.
- Important symbols/configuration: `struct fb_info_valkyrie` owns mapped framebuffer/MMIO and pseudo-palette; `valkyrie_var_to_par()` validates requested mode; `valkyriefb_set_par()` writes timing/depth/clock registers; `valkyrie_choose_mode()` chooses defaults from monitor sense and NVRAM; boot options parse `vmode:` and `cmode:`.
- Dependencies: `macmodes.h` for `mac_var_to_vmode`/`mac_vmode_to_var`, `valkyriefb.h` for register/mode tables, NVRAM, ADB/CUDA for clock programming, OF address lookup on non-`CONFIG_MAC`, and direct MMIO/IO register access.
- Integration role: Provides a platform-specific fbdev driver for old Macintosh hardware, converting generic `fb_var_screeninfo` requests into a small set of known Valkyrie register presets and handling CLUT updates/blanking.
- Risks: Cleanup is incomplete in the visible code path: no `module_exit`/remove hook, and the init failure path does not visibly `release_mem_region()` after `request_mem_region()` succeeds; mode support is narrow (8/16 bpp only, no virtual panning); physical addresses are hardcoded on `CONFIG_MAC`.
- Study notes: Follow `valkyriefb_init()` -> `valkyrie_choose_mode()` -> `valkyrie_init_info()`/`valkyrie_init_fix()` -> `valkyriefb_set_par()`. `read_valkyrie_sense()` and `set_valkyrie_clock()` are the hardware-specific pieces worth isolating first.

## `sources/bpf-next/drivers/video/fbdev/valkyriefb.h`
- Purpose: Hardware layout and static mode table definitions for `valkyriefb`.
- Important symbols/configuration: `VALKYRIE_REG_PADSIZE` changes register struct packing by architecture; `struct cmap_regs`, `struct vpreg`, `struct valkyrie_regs` model MMIO layout; `struct valkyrie_regvals` stores register preset data; `valkyrie_reg_init[]` maps `VMODE_*` indices to supported presets.
- Dependencies: `VMODE_MAX` and mode numbering come from `macmodes.h`; `valkyriefb.c` consumes these tables directly.
- Integration role: Acts as the static hardware description for `valkyriefb.c`, especially the `pitch[]`, mode register value, and clock parameter tuples used during validation and modeset.
- Risks: This header contains actual data definitions, not just declarations, so it assumes single-compilation-unit inclusion; unsupported mode/depth combinations are represented as `pitch[...] == 0`, so callers must validate carefully.
- Study notes: The key mapping is `video mode` -> `valkyrie_reg_init[vmode - 1]` -> register preset/pitch requirement. Non-`CONFIG_MAC` builds gain extra 1024x768 presets (modes 14/15/17).

## `sources/bpf-next/drivers/video/fbdev/vesafb.c`
- Purpose: Generic VESA framebuffer that uses boot-time `screen_info` and does not re-enter the BIOS for mode setting after boot.
- Important symbols/configuration: `vesafb_probe()` derives geometry/depth/PMI info from `struct screen_info`; `vesafb_setup()` parses `inverse`, `redraw/ypan/ywrap`, `vgapal/pmipal`, `mtrr`, `vtotal`, `vremap`; `vesa_setpalette()` and `vesafb_pan_display()` optionally use VGA registers or PMI on i386; `vesafb_destroy()` owns teardown.
- Dependencies: `sysfb` platform data, aperture management, `screen_info`/`video.S` boot setup, VGA ports, optional protected mode interface pointers from BIOS.
- Integration role: Low-complexity fallback fbdev driver for systems already placed into a VESA linear framebuffer mode by firmware/boot code.
- Risks: It trusts boot firmware’s `screen_info` heavily; mode switching is absent; request failures for video memory/VGA IO are tolerated and may mask resource conflicts; 8bpp palette mutability depends on VGA compatibility or PMI availability.
- Study notes: The probe path is the whole design: parse boot info, size/map memory, optionally configure PMI/panning, register fb. Compare with `uvesafb.c` to see what functionality is missing by design.

## `sources/bpf-next/drivers/video/fbdev/vfb.c`
- Purpose: Pure software virtual framebuffer backed by vmalloc’d RAM, mainly for testing or headless/demo use.
- Important symbols/configuration: `videomemorysize`, `mode_option`, and `vfb_enable` are module/boot controls; `vfb_check_var()` enforces geometry/bpp/memory limits; `vfb_set_par()` derives `fix.visual` and `line_length`; `vfb_mmap()` exposes the vmalloc buffer to userspace.
- Dependencies: fbdev core helpers like `fb_find_mode`, vmalloc/remap helpers, platform device self-registration.
- Integration role: Minimal fbdev implementation with no hardware IO, useful as a reference driver for fbdev semantics such as colormap handling, panning, and mmap.
- Risks: Single global `videomemory` assumes one device instance; `fix.smem_start` is a kernel virtual address rather than physical memory and is only meaningful in this driver’s mmap path; enablement is opt-in and easy to miss for built-in kernels.
- Study notes: `framebuffer_alloc(sizeof(u32) * 256, ...)` plus `info->pseudo_palette = info->par; info->par = NULL;` is intentional and worth noticing. The central flow is `vfb_probe()` -> `fb_find_mode()` -> `register_framebuffer()`.

## `sources/bpf-next/drivers/video/fbdev/vga16fb.c`
- Purpose: Legacy EGA/VGA framebuffer driver for planar 4bpp, some VGA 8bpp/nonstd modes, and direct register-level drawing acceleration.
- Important symbols/configuration: `struct vga16fb_par` stores saved VGA state and computed CRTC values; helpers like `setmode`, `setmask`, `setsr`, `setcolor` manipulate VGA graphics controller registers; `vga16fb_check_var()` synthesizes CRTC timing/state; `vga16fb_set_par()` programs the hardware; custom `fillrect`, `copyarea`, and `imageblit` use latch/plane behavior directly.
- Dependencies: VGA/EGA IO ports and register model, `sysfb` boot data, generic cfb helpers for fallback packed-pixel paths, aperture/resource APIs.
- Integration role: Covers hardware below VESA/LFB expectations and implements both display mode programming and primitive acceleration for old VGA-style memory layouts.
- Risks: Extremely stateful direct hardware manipulation; some paths are marked with FIXME/fudge values (for example hardcoded text font height); resource sharing with vgacon/other VGA users is acknowledged but not really solved; mode support is limited to specific boot video modes.
- Study notes: Read `vga16fb_check_var()` and `vga16fb_set_par()` together: the first computes the complete CRTC image, the second commits it. The drawing helpers only make sense once the VGA latch/set-reset model is understood.

## `sources/bpf-next/drivers/video/fbdev/via/Makefile`
- Purpose: Build manifest for the VIA framebuffer module.
- Important symbols/configuration: `obj-$(CONFIG_FB_VIA) += viafb.o`; `viafb-y := ...` lists all objects linked into the final module.
- Dependencies: Kconfig symbol `CONFIG_FB_VIA` and the named source files.
- Integration role: Shows that the VIA driver is a multi-file monolith, with acceleration, outputs, EDID, clocks, GPIO, and modesetting split across many compilation units.
- Risks: Research on this subset is necessarily partial because the object list references many files not shown here (`viafbdev.o`, `lcd.o`, `ioctl.o`, `viamode.o`, `share.h` consumers, etc.).
- Study notes: This file is the quickest map of subsystem boundaries inside the VIA driver.

## `sources/bpf-next/drivers/video/fbdev/via/accel.c`
- Purpose: Implements VIA hardware 2D engine setup, engine reset, bitblt submission, cursor/VQ reservation, and idle waiting.
- Important symbols/configuration: `viafb_set_bpp()` programs `VIA_REG_GEMODE`; `hw_bitblt_1()` and `hw_bitblt_2()` are chip-family-specific blit command emitters; `viafb_setup_engine()` picks the correct blit backend from `gfx_chip_name` and carves VRAM for cursor/VQ/camera; `viafb_reset_engine()` initializes engine/VQ/cursor registers; `viafb_wait_engine_idle()` busy-waits on status bits.
- Dependencies: MMIO engine base from `via-core`/shared device state, register constants from `accel.h`, chip IDs from `chip.h`, and shared per-device state in `struct viafb_par`.
- Integration role: This is the acceleration backend that other VIA fbdev code can call through `shared->hw_bitblt`, and it also reserves framebuffer subregions needed by cursor and command queue features.
- Risks: Heavy reliance on magic register layouts and bit encodings; no visible locking around engine submission; `fbmem_free` is decremented for cursor/VQ/camera without visible underflow checks; busy-wait loops can spin until `MAXLOOP` and only log on failure.
- Study notes: The important split is old engine layout (`hw_bitblt_1`) vs M1/VX layout (`hw_bitblt_2`). `viafb_setup_engine()` is the entry point that binds those implementations into the larger driver.

## `sources/bpf-next/drivers/video/fbdev/via/accel.h`
- Purpose: Constant and prototype header for the VIA acceleration/MMIO engine.
- Important symbols/configuration: Defines MMIO base offsets, cursor/VQ sizes, 2D register addresses, GE command bits, engine status masks, and exported helpers (`viafb_setup_engine`, `viafb_reset_engine`, `viafb_show_hw_cursor`, `viafb_wait_engine_idle`).
- Dependencies: Shared by VIA acceleration and higher-level modesetting code; assumes `struct viafb_par` from other headers.
- Integration role: Encodes the register/bitfield contract that `accel.c` and the rest of the VIA driver use when programming the engine.
- Risks: Large macro surface with chipset-specific subtleties; correctness depends on callers using the right register family/status mask for the detected engine generation.
- Study notes: `VIA_GEC_*`, `VIA_REG_*`, and the `VIA_BITBLT_*` op IDs are the key vocabulary for reading `accel.c`.

## `sources/bpf-next/drivers/video/fbdev/via/chip.h`
- Purpose: Central chip, transmitter, LVDS, and settings type definitions for the VIA framebuffer stack.
- Important symbols/configuration: `UNICHROME_*` chip IDs and PCI DIDs; `enum via_2d_engine`; TMDS/LVDS transmitter IDs and I2C addresses; `struct chip_information`, `struct tmds_chip_information`, `struct lvds_chip_information`, and display-setting structs.
- Dependencies: Pulled in by the VIA umbrella headers and used throughout detection/modesetting/output routing code.
- Integration role: Provides the driver’s internal “hardware inventory” schema: what chip is present, what 2D engine it has, and what external/internal panel transmitters exist.
- Risks: Most fields are plain ints/macros rather than stronger enums/flags; a wrong `gfx_chip_name` cascades into many wrong switch branches elsewhere.
- Study notes: `chip_information` is the top-level per-device descriptor that later files populate and consult.

## `sources/bpf-next/drivers/video/fbdev/via/debug.h`
- Purpose: Compile-time debug/warn logging controls for the VIA driver.
- Important symbols/configuration: `VIAFB_DEBUG` gates `DEBUG_MSG`, `VIAFB_WARN` gates `WARN_MSG`; both compile to `no_printk` when disabled.
- Dependencies: `linux/printk.h`.
- Integration role: Lightweight instrumentation layer used across VIA files without paying runtime cost when disabled.
- Risks: Warning output is also compiled out by default here, so some diagnostic sites disappear entirely in normal builds.
- Study notes: If tracing behavior in this driver, first check whether these macros are enabled in the build.

## `sources/bpf-next/drivers/video/fbdev/via/dvi.c`
- Purpose: Detects/configures VIA DVI/TMDS hardware, queries EDID over DDC, chooses DVI timing constraints, and enables/disables DVI output paths.
- Important symbols/configuration: `viafb_tmds_trasmitter_identify()` probes VT1632 or integrated TMDS; `viafb_dvi_sense()` toggles pads/registers and checks hotplug/DDC; `viafb_dvi_query_EDID()` looks for EDID v1 header bytes; `dvi_get_panel_size_from_DDCv1()` parses descriptor blocks for max pixel clock; `viafb_dvi_set_mode()` may swap to reduced blanking when `max_pixel_clock` is exceeded; `viafb_dvi_enable/disable()` programs output routing/skew/power.
- Dependencies: `linux/via_i2c.h`, `linux/via-core.h`, many global VIA state variables (`viaparinfo`, platform/layout flags), and register helpers/macros from the VIA stack.
- Integration role: This is the DVI-specific output module that feeds panel capability data into modesetting and then applies the output-interface-specific register sequence during `viafb_setmode()`.
- Risks: Strong dependence on mutable global singleton state; EDID handling is very shallow and only extracts one descriptor type; `viafb_dvi_query_EDID()` restores the TMDS target address only on the success path shown here, so a failed probe can leave the global target address changed.
- Study notes: Track three stages separately: transmitter identification, DDC/EDID capability probing, and final output enable. The global `tmds_chip_info.output_interface` field is the routing pivot.

## `sources/bpf-next/drivers/video/fbdev/via/dvi.h`
- Purpose: Public DVI/TMDS constants and function declarations for the VIA driver.
- Important symbols/configuration: VT1632 device ID constants, panel ID macros, EDID version macros, connector type flags, and exported function prototypes for sense/enable/disable/mode setup.
- Dependencies: Consumed by `global.h` and DVI-related implementation files.
- Integration role: Declares the DVI-side interface used by the higher-level VIA modesetting logic.
- Risks: Mostly macro-based API; some naming is inconsistent/typo-prone (`GET_DVI_SZIE_BY_HW_STRAPPING`).
- Study notes: The file is mainly a symbol index for understanding `dvi.c`.

## `sources/bpf-next/drivers/video/fbdev/via/global.c`
- Purpose: Defines the VIA driver’s global mutable state defaults.
- Important symbols/configuration: Global flags for display topology and device state (`viafb_platform_epia_dvi`, `viafb_display_hardware_layout`, `viafb_DeviceStatus`, `viafb_refresh*`, `viafb_CRT_ON`, `viafb_DVI_ON`, `viafb_LCD_ON`, `viafb_SAMM_ON`, hotplug geometry, primary device) plus singleton pointers (`viafbinfo`, `viafbinfo1`, `viaparinfo`, `viaparinfo1`).
- Dependencies: Referenced across the VIA driver through `extern` declarations in `global.h`.
- Integration role: This is the central global state store that lets separate VIA compilation units coordinate display routing, refresh/mode defaults, and the “current” framebuffer instances.
- Risks: Singleton design means poor isolation for multiple devices, dual-fb complexity, and no visible synchronization for concurrent access.
- Study notes: Many later functions implicitly operate on these globals rather than explicit parameters, so keep this file open while reading the VIA code.

## `sources/bpf-next/drivers/video/fbdev/via/global.h`
- Purpose: Umbrella header for the VIA framebuffer driver.
- Important symbols/configuration: Pulls in most VIA subsystems (`viafbdev.h`, `chip.h`, `accel.h`, `share.h`, `dvi.h`, `viamode.h`, `hw.h`, `lcd.h`, `ioctl.h`, `via_utility.h`, `vt1636.h`, `tblDPASetting.h`) and declares the globals defined in `global.c`.
- Dependencies: fbdev core, PCI/IO helpers, proc/console/timer headers, optional `olpc` helper on x86.
- Integration role: Gives nearly every VIA source file a shared namespace and type universe, simplifying inclusion at the cost of tight coupling.
- Risks: High transitive coupling and large include surface make the driver hard to reason about locally; many files rely on globals instead of narrow interfaces.
- Study notes: This header is the best quick summary of what the VIA driver considers “core” subsystems.

## `sources/bpf-next/drivers/video/fbdev/via/hw.c`
- Purpose: Core VIA hardware programming layer for clocks, FIFO/fetch tuning, DAC/LUT init, source routing, device power/state control, timing register loading, and top-level modeset orchestration.
- Important symbols/configuration: PLL limit tables (`cle266_pll_limits`, `k800_pll_limits`, `cx700_pll_limits`, `vx855_pll_limits`); register templates (`common_vga`, `scaling_parameters`); FIFO/fetch register descriptors; palette LUT table; source/state helpers (`via_set_source`, `via_set_state`, `via_set_sync_polarity`); timing/clock helpers (`var_to_timing`, `viafb_fill_crtc_timing`, `viafb_set_vclock`); init paths (`viafb_init_chip_info`, `init_gfx_chip_info`, `init_tmds_chip_info`, `init_lvds_chip_info`); full modeset path `viafb_setmode()`.
- Dependencies: Almost every VIA subsystem: global singleton state, clock backend (`via_clock.h`), DVI/LCD helpers, chipset tables/macros, register IO helpers, and mode tables not shown here.
- Integration role: This is the coordination hub of the VIA driver. Higher-level policy resolves desired outputs/modes, and `viafb_setmode()` performs the sequencing: screen off, device off, base register init, timing/pitch/depth/source programming, per-output modeset, sync polarity, clock state, device on.
- Risks: Very large magic-register surface with chipset-specific branches; many functions implicitly read/write global singleton state; validation is uneven and spread across other files; correctness depends on data/macros/tables outside this prompt.
- Study notes: For control flow, start with `viafb_setmode()`. For platform discovery, read `viafb_init_chip_info()` plus `init_gfx_chip_info()` and the output-interface init helpers. For signal routing, `viafb_set_iga_path()`, `via_set_source()`, and `via_set_state()` are the main pivots.
