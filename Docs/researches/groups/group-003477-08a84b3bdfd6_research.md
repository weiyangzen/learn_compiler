## `sources/bpf-next/drivers/video/fbdev/Kconfig`
Purpose: top-level `fbdev` Kconfig menu for legacy framebuffer drivers. `menuconfig FB` enables the subsystem, selects `FB_CORE` and `FB_NOTIFY`, and exposes a very large catalog of platform-, bus-, and chipset-specific drivers plus helper features.

Important symbols/configuration:
- Core gate: `FB` is the root tristate; most drivers depend on it, many require `FB = y` to avoid module/runtime issues on tightly coupled firmware or platform hardware.
- Helper/feature toggles: repeated `select` usage wires in `FB_IOMEM_HELPERS`, `FB_IOMEM_FOPS`, `FB_MODE_HELPERS`, `VIDEOMODE_HELPERS`, `FB_SYSMEM_HELPERS[_DEFERRED]`, `FB_DDC`, `FB_BACKLIGHT`, `APERTURE_HELPERS`, `VGASTATE`, etc.
- Architecture scoping is explicit: many drivers are only offered on `SPARC`, `PPC`, `ARM`, `MIPS`, `PARISC`, `X86`, `AMIGA`, `ATARI`, `TC`, `PCI`, `USB`, `OF`, or `COMPILE_TEST`.
- Submenus and inclusions: `source "drivers/video/fbdev/geode/Kconfig"`, `omap`, `omap2`, `mmp`, and `core/Kconfig` split the tree into subdomains.

Dependencies:
- Encodes compile-time relationships to subsystems like `PCI`, `USB`, `I2C`, `BACKLIGHT_CLASS_DEVICE`, `LCD_CLASS_DEVICE`, `OF`, `EFI`, `SYSFB`, `CONNECTOR`, and architecture feature flags.
- Some options gate optional companion functionality, e.g. `FB_MATROX_I2C` for monitor/DDC and second-head support, `FB_NVIDIA_I2C`, `FB_RADEON_BACKLIGHT`, `FB_3DFX_ACCEL`.

Integration role:
- This file is the build-time contract for the whole `drivers/video/fbdev` subtree. It determines which objects/directories in the Makefile participate in the build and which helper libraries are pulled in transitively.
- It also documents intended usage and constraints for old hardware paths that are otherwise hard to discover in code.

Risks:
- Heavy use of `select` can hide transitive requirements and make minimal configurations harder to reason about.
- Several entries are legacy or hardware-specific enough that invalid combinations are mostly prevented only by Kconfig dependencies, not by runtime detection.
- Some options expose deprecated or dangerous behavior, e.g. `FB_VIA_DIRECT_PROCFS`.

Study notes:
- Read Kconfig alongside the Makefile: every `CONFIG_FB_*` here maps directly to an object or subdirectory there.
- The file clearly separates true legacy fbdev drivers from firmware/simple framebuffer fallbacks like `FB_VESA`, `FB_EFI`, and `FB_SIMPLE`.

## `sources/bpf-next/drivers/video/fbdev/Makefile`
Purpose: maps `CONFIG_FB_*` selections to the actual fbdev objects and subdirectories compiled into the kernel.

Important symbols/configuration:
- `obj-y += core/` makes common fbdev core code unconditional within this directory.
- Helper objects are conditionally added for shared logic: `macmodes.o`, `sbuslib.o`, `wmt_ge_rops.o`.
- Hardware drivers are mostly one-object mappings such as `CONFIG_FB_ACORN -> acornfb.o`, `CONFIG_FB_ARC -> arcfb.o`, `CONFIG_FB_ASILIANT -> asiliantfb.o`.
- Some configs pull in subdirectories rather than a single TU: `matrox/`, `riva/`, `nvidia/`, `aty/`, `sis/`, `via/`, `kyro/`, `savage/`, `geode/`, `mb862xx/`, `omap/`, `omap2/`, `mmp/`.

Dependencies:
- Entirely driven by Kconfig symbol names; no local conditionals beyond `obj-$(CONFIG_...)`.
- A few entries intentionally duplicate helper objects when needed, e.g. `CONFIG_FB_ATY += aty/ macmodes.o`.

Integration role:
- It is the concrete build manifest for the fbdev tree. Kconfig decides whether a symbol exists; this file decides which source files are linked for that symbol.
- Ordering is meaningful in comments: hardware-specific drivers first, then platform/fallback drivers, then `vfb` last as a testing-only device.

Risks:
- Shared subdirectory/object reuse means symbol ownership is not one-to-one; e.g. `aty/` services multiple configs.
- Unconditional `obj-y += omap/` and `omap2/` means those directories must internally self-gate their contents correctly.

Study notes:
- This file is the quickest way to trace from a config symbol to an implementation file.
- Comparing this with Kconfig exposes which features are pure helpers versus user-visible drivers.

## `sources/bpf-next/drivers/video/fbdev/acornfb.c`
Purpose: framebuffer driver for Acorn platforms using VIDC/VIDC20 display hardware. It owns mode selection, timing validation/programming, DMA base updates, palette programming, boot option parsing, and platform-driver registration.

Important symbols/configuration:
- Global state is largely singleton-style: `static struct fb_info fb_info`, `current_par`, `current_vidc`.
- Defaults are hardcoded as `640x480x4` via `DEFAULT_XRES/YRES/BPP`.
- `monspecs[]` translates RISC OS monitor types into `fb_monspecs`; `acornfb_parse_mon`, `acornfb_parse_montype`, and `acornfb_parse_dram` parse boot options.
- `acornfb_check_var()` validates pixel format, pixel rate (`acornfb_valid_pixrate()` comes from included platform support), adjusts timing/memory layout, and enforces monitor limits.
- `acornfb_set_par()` computes palette mode/visual, programs DMA registers, updates display start, and calls `acornfb_set_timing()`.
- Under `HAS_VIDC20`, `acornfb_set_timing()` and `acornfb_setcolreg()` perform detailed register-level programming, including VIDC20 timing registers, sync polarity, bus width, and 16/32bpp palette behavior.

Dependencies:
- Linux fbdev core: `fb_find_mode`, `fb_set_var`, `register_framebuffer`, `struct fb_ops`.
- Platform-specific hardware APIs/macros: `mach/hardware.h`, `mach/acornfb.h`, `vidc_writel`, `iomd_writel`, `memc_write`, `SCREEN_BASE`, `SCREEN_START`, `acornfb_default_control()`, `acornfb_vidc20_find_rates()`.
- DMA allocation is used on non-VRAM VIDC20 systems via `dma_alloc_wc()`.

Integration role:
- Kconfig exposes it only for built-in Acorn ARM systems (`FB_ACORN` depends on `FB = y` and `ARCH_ACORN`), which matches the driver’s use of static global state and platform boot assumptions.
- It integrates as a `platform_driver` named `"acornfb"` and consumes boot options through `fb_get_options("acornfb", ...)`.

Risks:
- Global singleton `fb_info`/`current_par` means no multi-device support and fragile lifetime assumptions.
- Mode logic depends on platform helpers/macros not visible here; correctness of pixel-rate acceptance and default register values is partly external.
- Some comments explicitly note broken/unfinished behavior, e.g. blanking on 8bpp VIDC and startup sync polarity support.
- `acornfb_detect_monitortype()` currently hardcodes SVGA (`return 4`), so autodetection is effectively stubbed.

Study notes:
- The main flow is `probe -> parse options -> choose monitor spec/default mode -> allocate memory if needed -> fb_find_mode -> fb_set_var/register_framebuffer`.
- `acornfb_adjust_timing()` is important because it couples visible mode validation with framebuffer memory packing, ywrap feasibility, and hardware alignment rules.

## `sources/bpf-next/drivers/video/fbdev/acornfb.h`
Purpose: local hardware/header companion for `acornfb.c`, defining palette layouts, per-device parameter structs, VIDC timing structs, and VIDC20 register bitfields.

Important symbols/configuration:
- `VIDC_PALETTE_SIZE` and `VIDC_NAME` are only defined under `HAS_VIDC20`.
- `union palette` models both old VIDC and VIDC20 palette word layouts.
- `struct acornfb_par` carries runtime state: device pointer, screen end, DRAM/VRAM sizing, monitor type, DPMS flag, full palette cache, and `pseudo_palette`.
- `struct vidc_timing` holds the synthesized timing register set programmed by `acornfb_set_timing()`.
- Large `#define` blocks enumerate VIDC20 control register encodings: `VIDC20_CTRL_*`, `VIDC20_ECTL_*`, `VIDC20_DCTL_*`.

Dependencies:
- Includes `asm/hardware/iomd.h` only when `HAS_VIDC20`; the rest is shared driver-local structure/bitfield metadata.
- Consumed directly by `acornfb.c`.

Integration role:
- Encapsulates ABI-like hardware register definitions so the implementation can build register words symbolically instead of using magic numbers everywhere.

Risks:
- This header assumes `VIDC_PALETTE_SIZE` exists when `struct acornfb_par` is compiled; practically that means the driver is really built for VIDC20-capable configurations.
- Bitfield structs for hardware palette words are implementation-sensitive; in-kernel code often tolerates this for fixed architectures, but it is still layout-sensitive C.

Study notes:
- The useful reading order is `struct acornfb_par`, then `struct vidc_timing`, then the `VIDC20_*` register macros.
- `EXTEND8`/`EXTEND4` are defined but not used in the visible source subset.

## `sources/bpf-next/drivers/video/fbdev/amifb.c`
Purpose: very full-featured framebuffer driver for Amiga native chipsets (OCS/ECS/AGA). It implements mode validation/translation, Copper list construction, hardware cursor support, vertical blank interrupt handling, blanking, panning/wrapping, and software raster ops specialized for Amiga planar/interleaved memory.

Important symbols/configuration:
- Compile-time chipset availability is controlled by `CONFIG_FB_AMIGA_OCS/ECS/AGA`; runtime helpers `IS_OCS/IS_ECS/IS_AGA` dispatch behavior based on detected hardware.
- `struct amifb_par` is the core mode/programming state: logical geometry, cursor state, bitplane pointers/modulos, display window parameters, sync/blank registers, and AGA fetch mode.
- `ami_decode_var()` is the central validator/translator from generic fbdev timings to Amiga hardware fields; it also decides whether smooth xpan/ywrap remain possible.
- `ami_encode_var()` reverses that mapping back into `fb_var_screeninfo`.
- `ami_update_par()`, `ami_build_copper()`, `ami_rebuild_copper()`, `ami_init_display()`, and `ami_update_display()` manage display DMA pointers and Copper programs.
- Cursor API is private and legacy: `FBIOGET_FCURSORINFO`, `FBIOPUT_VCURSORINFO`, `FBIOGET_CURSORSTATE`, `FBIOPUT_CURSORSTATE`.
- Software acceleration paths are custom: `bitcpy*`, `bitfill32`, `bitxor32`, `amifb_fillrect`, `amifb_copyarea`, `amifb_imageblit`, with `c2p_planar()` for chunky-to-planar conversion.

Dependencies:
- Deeply tied to Amiga hardware headers and globals: `asm/amigahw.h`, `asm/amigaints.h`, `amiga_chipset`, `amiga_vblank`, `amiga_chip_alloc/free`, `amiga_audio_min_period`, `amiga_custom`, `ZTWO_*`.
- Relies on fbdev core plus Amiga platform IRQ/Copper DMA facilities.
- Uses `c2p.h` for planar conversion.

Integration role:
- Registered as a platform driver `"amiga-video"` via `module_platform_driver_probe()`, so it probes once and is not intended for hotplug/unbind.
- Kconfig suboptions choose which Amiga chipsets the same source supports; runtime logic then adjusts capabilities and default modes.

Risks:
- Very stateful interrupt-driven design: `do_vmode_full`, `do_vmode_pan`, `do_blank`, `do_cursor`, `is_blanked`, `currentcop` are global/static and implicitly synchronized by VBlank/Copper behavior.
- Hardware-specific cursor ioctls are nonstandard and only meaningful for this driver.
- Comments acknowledge historical complexity and hardware timing fragility; mode translation is full of chipset-dependent constraints and magic thresholds.
- Some inline assembly fast paths are `__mc68000__`-specific; alternate C paths exist but hardware validation matters.

Study notes:
- The key conceptual path is generic fb mode -> `ami_decode_var()` -> Copper/display register state -> VBlank interrupt applying latched changes.
- The long header comment is not fluff; it explains the timing model and DMA/fetch constraints that the rest of the file directly encodes.

## `sources/bpf-next/drivers/video/fbdev/arcfb.c`
Purpose: framebuffer driver for the Arc monochrome LCD board built from KS108 controller tiles. It maintains a flat shadow framebuffer in RAM and pushes changed regions to a tiled/paged GPIO-driven LCD.

Important symbols/configuration:
- Module parameters define nearly the whole hardware contract: `num_cols`, `num_rows`, `dio_addr`, `cio_addr`, `c2io_addr`, `tuhold`, `splashval`, `nosplash`, `arcfb_enable`, `irq`.
- `struct arcfb_par` stores IO addresses, chip-select lookup table `cslut`, optional IRQ, refcount, spinlock, and back-pointer to `fb_info`.
- Low-level KS108 helpers: `ks108_writeb_ctl`, `ks108_writeb_data`, `ks108_set_start_line`, `ks108_set_yaddr`, `ks108_set_xaddr`, `ks108_clear_lcd`.
- Update pipeline is hierarchical: `arcfb_damage_range/area` -> `arcfb_lcd_update()` -> `_horiz()` -> `_vert()` -> `_page()`, converting shadow-buffer rectangles into 64x64 tile and 8-line page writes.
- Deferred sysmem helpers are used through `FB_GEN_DEFAULT_DEFERRED_SYSMEM_OPS` and `__FB_DEFAULT_DEFERRED_OPS_*`.

Dependencies:
- Depends on generic fb deferred-I/O/sysmem helper macros from fbdev core.
- Uses raw port I/O (`inb/outb`) and optional IRQ signaling from the Arc board.
- Exposes extra ioctls from `<linux/arcfb.h>` such as `FBIO_WAITEVENT` and `FBIO_GETCONTROL2`.

Integration role:
- `arcfb_init()` only activates when `arcfb_enable` is set, then self-registers both a platform driver and a synthetic platform device named `"arcfb"`.
- The driver is intentionally non-autoprobed; users must provide geometry and IO resources manually.

Risks:
- Hardware discovery is effectively absent; missing or wrong IO parameters only fail late.
- `par->cslut` is initialized only for two entries in visible code, so larger `num_cols*num_rows` configurations appear underdefined here.
- The LCD update code assumes tight geometric properties and bit packing; off-by-one or geometry mismatches would manifest as corrupted tile updates rather than clean failures.
- Waitqueue/IRQ path is optional; `FBIO_WAITEVENT` is invalid without IRQ support.

Study notes:
- Treat this as a shadow-buffer plus flush engine, not a memory-mapped framebuffer.
- The most important logic to inspect is the rectangle decomposition in `arcfb_lcd_update_*`, because that is where flat fb coordinates are converted to KS108 page writes.

## `sources/bpf-next/drivers/video/fbdev/arkfb.c`
Purpose: PCI framebuffer driver for the ARK 2000PV with ICS5342 DAC. It uses the kernel’s SVGA/VGA helper infrastructure for timing, format matching, register save/restore, tile ops, and mode programming.

Important symbols/configuration:
- `struct arkfb_info` keeps DAC state, saved VGA register image (`vgastate`), open/refcount serialization, and pseudo-palette.
- `arkfb_formats[]` defines supported logical formats, including text mode, 4bpp packed and interleaved planar, 8bpp pseudocolor, and 16/24/32bpp truecolor.
- `ark_timing_regs` plus the `ark_*_regs` arrays describe how generic timings map into ARK CRT register bits.
- Specialized rendering paths exist for 4bpp: `arkfb_iplan_imageblit`, `arkfb_iplan_fillrect`, `arkfb_cfb4_imageblit`; fallback is standard `cfb_*`.
- DAC support is abstracted behind `struct dac_info`/`dac_ops`; the visible implementation is `ics5342_*` with PLL computation via `svga_compute_pll()`.
- `arkfb_set_par()` is the mode programming core: it configures VGA defaults, ARK extended regs, FIFO threshold, offset, DAC mode, pixel clock, timings, and clears VRAM.

Dependencies:
- Linux VGA/SVGA helper stack: `<linux/svga.h>`, `save_vga/restore_vga`, `svga_match_format`, `svga_check_timings`, `svga_set_timings`, tile helpers, `vgastate`.
- PCI and aperture helpers, plus write-combining setup via `arch_phys_wc_add/del`.
- Direct VGA IO ports via `vga_r*`/`vga_w*`.

Integration role:
- Registered as a normal PCI driver matching `PCI_DEVICE(0xEDD8, 0xA099)`.
- Enforces “primary VGA only” with `svga_primary_device()` because it lacks VGA arbitration.
- Uses fbdev open/release to save and restore VGA hardware state around active use.

Risks:
- Secondary devices are explicitly ignored, so multi-VGA scenarios are intentionally unsupported.
- Many fast paths assume 8-pixel alignment or specific 4bpp layouts and silently fall back only in some cases.
- `arkfb_set_par()` programs many chipset-specific registers directly; debugging bad modes requires understanding both SVGA helper semantics and ARK extensions.
- Suspend/resume only reprograms hardware when `ref_count != 0`, which matches its open/save model but means state assumptions are user-count sensitive.

Study notes:
- The most useful way to read this file is by layers: format/timing tables -> DAC abstraction -> fb ops -> PCI probe.
- The driver is a good example of how old PCI VGA fbdev drivers reuse shared SVGA helper code instead of open-coding full mode math.

## `sources/bpf-next/drivers/video/fbdev/asiliantfb.c`
Purpose: PCI framebuffer driver for the Asiliant/Chips 69000 family. It directly programs MMIO-indexed VGA-compatible register banks, computes the display PLL, initializes chipset state, and registers a basic fbdev interface.

Important symbols/configuration:
- MMIO register access is wrapped through `mm_write_*` helpers and `mmio_base`, targeting XR/FR/CR/GR/SR/AR indexed register spaces.
- `asiliant_calc_dclk2()` computes PLL `m/n/div` values from `pixclock` without `long long` heavy math in the hot path.
- `asiliant_set_timing()` maps `fb_var_screeninfo` timings into CRT/frame registers and switches between LCD/CRT framing for one specific `640x480@39722` case.
- `asiliantfb_check_var()` validates pixel clock range, forces virtual size to visible size, and normalizes color channel layout for 8/16/24bpp.
- `asiliantfb_set_par()` selects pixel pipeline mode and blitter mode based on bpp, writes PLL values, updates `fix.line_length`/`fix.visual`, and programs timing registers.
- Static init tables `chips_init_sr/gr/ar/cr/fr/xr[]` provide a large hardcoded hardware bootstrap used by `chips_hw_init()`.

Dependencies:
- PCI + aperture helpers for device ownership, raw MMIO via `ioremap`, and direct PCI config writes.
- Minimal fbdev integration: basic `fb_ops`, colormap allocation, pseudo-palette for truecolor.

Integration role:
- Registered as a PCI driver for `PCI_VENDOR_ID_CT` / `PCI_DEVICE_ID_CT_69000`.
- Probe flow is simple: reserve BAR0, allocate `fb_info`, map 8 MB MMIO/framebuffer space, poke PCI config, initialize fbdev state, register framebuffer, then initialize hardware.

Risks:
- Very hardware-specific and table-driven; the correctness of many magic register values depends on undocumented or hard-to-find chipset behavior.
- `asiliantfb_check_var()` only meaningfully handles 8/16/24bpp; unsupported layouts fail, and virtual resolution/panning are effectively disabled by forcing virtual == visible.
- `asiliant_set_timing()` has a hardcoded LCD special case and otherwise blunt CRT path selection, which suggests narrow tested coverage.
- The driver maps a fixed `0x800000` region regardless of actual BAR length and uses direct PCI config writes like `pci_write_config_dword(dp, 4, 0x02800083)`, so portability/safety assumptions are limited.

Study notes:
- Read this as a direct-register legacy driver, not one using shared VGA/SVGA helpers.
- The critical pieces are the PLL computation in `asiliant_calc_dclk2()`, the register bootstrap tables, and the color-mode switch in `asiliantfb_set_par()`.
