## `sources/bpf-next/drivers/video/fbdev/stifb.c`
- Purpose: HP PARISC `fbdev` driver for STI/NGLE-family framebuffers, wrapping low-level register programming for Artist/CRX/HCRX variants and exposing standard `fb_ops`.
- Important symbols/config: `struct stifb_info` carries `fb_info`, STI ROM/device IDs, pseudo-palette, and `deviceSpecificConfig`; chipset access is mostly macro-driven (`READ_WORD`, `WRITE_WORD`, `SETUP_FB`, `SETUP_HW`); boot options come from `stifb_setup()` via `stifb=off` and `stifb=bpp:...`; compile-time `FALLBACK_TO_1BPP` is disabled.
- Dependencies: hard-coupled to PARISC/STI infrastructure via `<video/sticore.h>`, `sti_get_rom()`, `sti_onscreen_x/y()`, `gsc_readl/writel()`, `F_EXTEND()`, and STI region layout assumptions.
- Integration role: `stifb_init_fb()` probes supported graphics IDs, maps framebuffer/MMIO regions from STI regions, initializes mode/visual state, registers `fb_ops`, then `stifb_init_display()` performs per-chip plane, LUT, and blanking setup.
- Risks: several paths are visibly incomplete or stubbed (`ngleDepth8_ClearImagePlanes()`, `ngleDepth24_ClearImagePlanes()`, `ngleGetDeviceRomData()`), locking macros are no-ops, and `SETUP_HW()` spins on hardware status without timeout; behavior is highly register-sequence-sensitive.
- Study notes: `stifb_setcolreg()` is the clearest path for LUT programming, including the HCRX-specific `setHyperLutBltCtl()`/`START_COLORMAPLOAD()` path; `stifb_fillrect()` and `stifb_copyarea()` show the limited 2D accel interface; the long ID switch in `stifb_init_fb()` is the main compatibility matrix.

## `sources/bpf-next/drivers/video/fbdev/sunxvr1000.c`
- Purpose: minimal OF/platform framebuffer binding for Sun XVR-1000 on sparc64, assuming firmware already configured the device.
- Important symbols/config: `struct gfb_info` stores OF node, framebuffer base, dimensions, and pseudo-palette; `gfb_get_props()` reads `width`, `height`, `depth`; `gfb_set_fbinfo()` hardwires visual layout and allocates a 256-entry cmap.
- Dependencies: relies on Open Firmware properties and `platform_device` resources, especially `op->resource[6]` for framebuffer memory; uses generic `FB_DEFAULT_IOMEM_OPS`.
- Integration role: `gfb_probe()` maps the BAR/resource, fills `fb_info`, and registers a dumb memory-backed framebuffer named `gfb`.
- Risks: no mode-setting, blanking, accel, or remove path is implemented here; `line_length` is hardcoded to `16384`, so correctness depends on firmware/resource conventions matching that assumption.
- Study notes: color packing in `gfb_setcolreg()` is `0x00BBGGRR`, and `fix.visual` flips between `TRUECOLOR` and `PSEUDOCOLOR` only from OF `depth`; this is essentially a firmware handoff driver.

## `sources/bpf-next/drivers/video/fbdev/sunxvr2500.c`
- Purpose: simple PCI `fbdev` driver for Sun/3DLABS XVR-2500-class cards on sparc64, again mostly exposing firmware-established mode state.
- Important symbols/config: `struct s3d_info` tracks PCI device, OF node, mapped framebuffer, dimensions, and pseudo-palette; device IDs are enumerated in `s3d_pci_table`; `s3d_set_fbinfo()` establishes the fb layout.
- Dependencies: uses both PCI and OF, with geometry coming from OF properties and framebuffer aperture from PCI BAR 1; `aperture_remove_conflicting_pci_devices()` ensures ownership before enabling the card.
- Integration role: `s3d_pci_register()` enables the device, claims BAR 1, computes `line_length` from width/depth because OF `linebytes` is considered unreliable, maps VRAM, and registers the framebuffer.
- Risks: there is no remove callback in this file, so teardown/lifetime is incomplete in the visible code; no mode programming or DPMS exists, and pixel layout assumptions are fixed (`red@8`, `green@16`, `blue@24` in truecolor).
- Study notes: the comment about broken OF `linebytes` explains why stride is recomputed locally; `s3d_setcolreg()` only updates pseudo-palette entries 0..15 for truecolor console paths.

## `sources/bpf-next/drivers/video/fbdev/sunxvr500.c`
- Purpose: PCI `fbdev` driver for Sun XVR-500 / Expert3D hardware, with explicit RAMDAC access and a workaround for duplicated 8bpp framebuffers.
- Important symbols/config: `struct e3d_info` adds RAMDAC mapping, framebuffer offset registers, `fb8_buf_diff`, and a spinlock; `RAMDAC_VID_*` constants describe layout registers; `e3d_clut_write()` writes 10-bit CLUT entries.
- Dependencies: depends on PCI BAR 1 for registers/RAMDAC and BAR 0 for framebuffer memory, with offsets derived from RAMDAC video layout registers; OF properties still provide width/height/depth.
- Integration role: `e3d_pci_register()` reads the card’s live RAMDAC layout, computes the active 8bpp buffer base, maps VRAM, installs fb metadata, and registers the framebuffer.
- Risks: the comment admits incomplete understanding of the dual-8bpp/WID scheme; `e3d_imageblit()`, `e3d_fillrect()`, and `e3d_copyarea()` mirror operations into both 8bpp buffers as a hack, which is safe for visibility but not architecturally clean.
- Study notes: `RAMDAC_VID_CFG` stores `line_length` as a log2 field; `e3d_setcolreg()` writes both pseudo-palette and hardware CLUT; the file also filters out “secondary output” devices by requiring OF `device_type`.

## `sources/bpf-next/drivers/video/fbdev/tcx.c`
- Purpose: SBUS framebuffer driver for Sun TCX, including Brooktree DAC programming, SBUS mmap/ioctl helpers, and control-plane reset handling.
- Important symbols/config: `struct tcx_par` holds DAC/THC/TEC/control-plane mappings, SBUS mmap table, and `lowdepth`; OF property `tcx-8-bit` selects 8-bit-only behavior; `TCX_THC_MISC_*` flags drive blanking.
- Dependencies: built around `sbuslib.h` helpers such as `FB_DEFAULT_SBUS_OPS`, `sbusfb_mmap_helper()`, and `sbusfb_ioctl_helper()`; resource indices are fixed by SBUS device layout.
- Integration role: `tcx_probe()` maps RAM/DAC/TEC/THC resources, populates an SBUS mmap table, initializes the Brooktree DAC, resets the control plane, allocates cmap, and registers the framebuffer.
- Risks: `__tcx_set_control_plane()` linearly rewrites the full control plane and is triggered from reset/pan paths; correctness depends on resource index mapping and on `lowdepth` disabling the right SBUS mmap windows.
- Study notes: `tcx_pan_display()` does not pan in hardware; it just re-applies control-plane reset semantics. `tcx_blank()` manipulates sync/video bits directly in `thc_misc`, which is the main power-management path visible here.

## `sources/bpf-next/drivers/video/fbdev/tdfxfb.c`
- Purpose: full-featured PCI framebuffer driver for 3Dfx Banshee/Voodoo3/Voodoo5, including mode programming, optional 2D acceleration, hardware cursor, blanking, panning, and optional DDC/I2C.
- Important symbols/config: global knobs `nopan`, `nowrap`, `hwcursor`, `mode_option`, `nomtrr`; default mode templates `tdfx_fix`/`tdfx_var`; major hardware helpers include `do_calc_pll()`, `do_write_regs()`, `banshee_make_room()`, and optional accel ops under `CONFIG_FB_3DFX_ACCEL`.
- Dependencies: heavy use of `video/tdfx.h`, VGA indexed I/O (`video/vga.h`), PCI BAR0/BAR1/BAR2 layout, and optionally bit-banged I2C/DDC for EDID.
- Integration role: `tdfxfb_probe()` removes conflicting apertures, enables PCI, maps MMIO/VRAM/I/O ports, derives VRAM size from hardware registers, optionally probes EDID, picks a mode, allocates cmap, and registers the framebuffer with custom `fb_ops`.
- Risks: many hardware paths encode undocumented assumptions, especially in mode programming and accel; some accel code assumes dimensions stay below 4096; probe has a visible lifecycle asymmetry if `framebuffer_alloc()` fails after `pci_enable_device()`.
- Study notes: `tdfxfb_set_par()` is the core register synthesis path; truecolor uses pseudo-palette entries 0..15 only, while 8bpp programs the DAC directly; cursor glyphs are stored at the end of VRAM and require reserved alignment.

## `sources/bpf-next/drivers/video/fbdev/tgafb.c`
- Purpose: framebuffer driver for DEC 21030 TGA / SFB+, supporting both PCI and TurboChannel variants, with hardware mode setting, RAMDAC programming, and accelerated blit/fill/copy paths.
- Important symbols/config: `struct tga_par` comes from `video/tgafb.h`; default mode options differ by bus (`640x480@60` for PCI, `1280x1024@72` for TC); `tgafb_set_par()` computes timing registers, programs PLL via `tgafb_set_pll()`, and initializes BT485/BT459/BT463 RAMDACs depending on card type.
- Dependencies: integrates with both PCI and TC buses, uses TGA register macros from `video/tgafb.h`, and relies on bus-specific detection (`dev_is_pci`, `TGA_BUS_TC`).
- Integration role: `tgafb_register()` handles enable/map/probe, chooses a default mode database, allocates cmap, calls `tgafb_set_par()`, and registers one framebuffer instance; unregister reverses mapping and resource claims.
- Risks: busy-wait loops are common, pixel format support is intentionally narrow (8bpp or 32bpp only), and 32bpp copy acceleration is incomplete enough that generic fallback is used for many cases.
- Study notes: the accelerated image/fill/copy routines are worth reading because they document TGA’s odd write-driven command model; `tgafb_check_var()` also codifies key hardware constraints such as non-interlaced-only and line-width multiple-of-8 requirements.

## `sources/bpf-next/drivers/video/fbdev/tridentfb.c`
- Purpose: PCI framebuffer driver for multiple Trident TGUI/Blade/Image/Cyber chip families, with per-family accel backends, mode programming, flat-panel handling, DDC probing, panning, and blanking.
- Important symbols/config: `struct tridentfb_par` holds MMIO base, chip ID, panel state, function pointers for accel, and a DDC bit-bang adapter; module params include `mode_option`, `bpp`, `noaccel`, `center`, `stretch`, `fp`, `crt`, `memsize`, `memdiff`, and `nativex`.
- Dependencies: uses VGA indexed/MMIO register programming from `video/vga.h` and Trident-specific register IDs from `video/trident.h`; optional EDID comes from an `i2c-algo-bit` bus driven through VGA CRTC I2C bits.
- Integration role: `trident_pci_probe()` identifies the exact chip family, selects accel callbacks, maps MMIO/VRAM, detects panel/memory size, optionally reads EDID, finds a mode, allocates cmap, and registers the framebuffer.
- Risks: large amounts of hardware magic are encoded as raw register writes; `tridentfb_fix` is a mutable static shared across probes; requested memory regions are not visibly released in `trident_pci_remove()`; the non-module option parser’s `crt` branch sets `fp = 0` rather than `crt = 1`, which looks like a bug.
- Study notes: `tridentfb_set_par()` is the main timing/register path; the accel API is unified by function pointers (`init_accel`, `wait_engine`, `fill_rect`, `copy_rect`, `image_blit`), making family differences easier to trace than the raw register code.

## `sources/bpf-next/drivers/video/fbdev/udlfb.c`
- Purpose: USB framebuffer driver for DisplayLink devices, built around a system-memory shadow framebuffer, damage tracking, USB bulk command generation, and optional deferred I/O.
- Important symbols/config: module params `console`, `fb_defio`, `shadow`, `pixel_limit`; core state lives in `struct dlfb_data`; command synthesis uses `dlfb_set_register*()`, `dlfb_set_video_mode()`, `dlfb_compress_hline()`, and URB-pool helpers.
- Dependencies: tightly coupled to USB bulk/control transport, EDID parsing, fbdev deferred I/O, vmalloc-backed framebuffer memory, and DisplayLink protocol details (`0xAF` command prefix, separate 16bpp/8bpp bases, vendor descriptor parsing).
- Integration role: `dlfb_usb_probe()` validates endpoints, parses firmware/vendor limits, allocates `fb_info` plus URB pool, sets up mode lists from EDID or VESA fallback, enables the device, performs an initial modeset, registers the framebuffer, and exposes sysfs metrics plus writable EDID.
- Risks: performance and correctness depend on damage reporting quality; framebuffer reallocation is refused while mappings are active; the driver can operate without a backing buffer but loses change-elision; disconnect “virtualizes” the device and defers final free until all fb clients release.
- Study notes: `dlfb_render_hline()` and `dlfb_compress_hline()` are the key transport/compression logic; `dlfb_dpy_deferred_io()` shows the page-fault-based update path, while `DLFB_IOCTL_REPORT_DAMAGE` switches clients toward explicit damage reporting by effectively disabling normal defio latency.
