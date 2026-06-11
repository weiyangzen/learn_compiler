## `sources/bpf-next/drivers/video/fbdev/s3c-fb.c`
- Purpose: Samsung FIMD platform framebuffer driver; exposes one `fb_info` per hardware window, with window 0 also governing global LCD timing/output state. Core state lives in `struct s3c_fb`, per-window state in `struct s3c_fb_win`, and SoC/window capability tables in `s3c_fb_variant` / `s3c_fb_win_variant`.
- Important logic: `s3c_fb_check_var()` normalizes requested formats into hardware encodings, `s3c_fb_set_par()` programs buffer addresses/OSD/WINCON/alpha/blend state, `s3c_fb_blank()` and `s3c_fb_enable()` coordinate per-window enablement with runtime PM, and `s3c_fb_wait_for_vsync()` exposes `FBIO_WAITFORVSYNC` via IRQ-backed waitqueue state.
- Dependencies/integration/risk: tightly coupled to platform data (`struct s3c_fb_platdata`, `setup_gpio`, per-window config), Samsung register macros from `<video/samsung_fimd.h>`, clocks, DMA WC memory, and runtime PM. Risk areas are shadow register protection ordering, bpp aliasing to 32bpp formats, palette writes done directly despite comment history about deferred updates, and error paths in `s3c_fb_probe_win()` that allocate resources before all later steps succeed.

## `sources/bpf-next/drivers/video/fbdev/s3fb.c`
- Purpose: PCI fbdev driver for older S3 Trio/Virge chips, mixing VGA register programming, svga helpers, optional DDC, and text/graphics mode support. `struct s3fb_info` tracks chip identity, saved VGA state, pseudo-palette, open refcount, and optional DDC bus/MMIO state.
- Important logic: `s3fb_check_var()` validates formats/timings/memory against `s3fb_formats` and PLL limits; `s3fb_set_par()` is the main mode-set path with large chip-specific register sequences; `s3fb_open()` / `s3fb_release()` snapshot/restore VGA state around first/last user; blit helpers special-case 4bpp planar/packed paths for faster operations than generic `cfb_*`.
- Dependencies/integration/risk: depends on `linux/svga.h`, VGA register helpers, PCI BAR 0 linear framebuffer mapping, optional `CONFIG_FB_S3_DDC` bit-banged I2C, and fb mode parsing. Main risks are heavy undocumented magic register programming, chip-family branching in mode setup, silent alignment assumptions in custom blitters, and suspend/resume correctness hinging on `ref_count` rather than a more explicit hardware ownership model.

## `sources/bpf-next/drivers/video/fbdev/sa1100fb.c`
- Purpose: StrongARM SA1100/1110 platform LCD framebuffer driver, centered on machine-provided panel timing/power callbacks and a workqueue-managed controller state machine. `struct sa1100fb_info` is the main software/hardware state holder.
- Important logic: `sa1100fb_check_var()` clamps resolution/bpp and selects RGB layouts; `sa1100fb_set_par()` chooses visual type, palette placement, and calls `sa1100fb_activate_var()` to derive `LCCR*`/DMA shadow state; `set_ctrlr_state()` serializes enable/disable/re-enable/PM/CPUfreq transitions; palette handling splits truecolor pseudo-palette vs controller palette memory.
- Dependencies/integration/risk: depends on board `sa1100fb_mach_info`, DMA WC allocation with palette page prefix, SA1100 LCD registers from local header, GPIO/clk/IRQ/cpufreq hooks, and fb workqueue-based blanking. Risks are legacy board-callback assumptions, direct use of global SA1100 GPIO registers in `sa1100fb_setup_gpio()`, complex async state transitions, and the comment-admitted mismatch around `smem_start` semantics for mmap.

## `sources/bpf-next/drivers/video/fbdev/sa1100fb.h`
- Purpose: local register/driver-private header for `sa1100fb.c`; defines LCD register offsets, controller shadow/state structures, and state-machine constants.
- Important symbols: `struct sa1100fb_lcd_reg` mirrors `LCCR0-3`; `struct sa1100fb_info` bundles fbdev object, DMA mappings, palette/screen addresses, controller shadow registers, workqueue/lock/wait state, cpufreq notifier, and machine description pointer; `C_DISABLE`..`C_STARTUP` encode controller transitions.
- Dependencies/integration/risk: included by the driver alongside public `<video/sa1100fb.h>`, so it is the ABI boundary between generic platform data and driver-internal state. Study note: the separation between `map_*`, `screen_*`, `palette_*`, `dbar*`, and `reg_lccr*` is essential to reading the controller reprogramming flow.

## `sources/bpf-next/drivers/video/fbdev/savage/Makefile`
- Purpose: Kbuild wiring for the Savage fbdev driver family.
- Important configuration: `CONFIG_FB_SAVAGE` always builds `savagefb_driver.o`; `CONFIG_FB_SAVAGE_I2C` adds DDC support from `savagefb-i2c.o`; `CONFIG_FB_SAVAGE_ACCEL` adds 2D acceleration from `savagefb_accel.o`.
- Integration/study note: this file shows the driver is intentionally split into probe/modeset core, optional I2C EDID, and optional acceleration. Any code-path analysis should account for those compile-time feature gates.

## `sources/bpf-next/drivers/video/fbdev/savage/savagefb-i2c.c`
- Purpose: DDC/EDID support for Savage chips via bit-banged I2C over either VGA CRT registers or MMIO GPIO-like registers.
- Important logic: chip-specific GPIO callbacks (`prosavage_*`, `savage4_*`) feed `i2c_algo_bit`; `savagefb_create_i2c_busses()` selects the right register block by chipset/revision; `savagefb_probe_i2c_connector()` prefers DDC EDID but falls back to firmware EDID.
- Dependencies/integration/risk: depends on `struct savagefb_par` from `savagefb.h`, fb EDID helpers, and Kconfig-gated build inclusion. Risks are register-selection fragility across chip revisions, use of `strcpy()` into adapter name, and DDC bus availability being implicit through `par->chan.par` rather than stronger capability flags.

## `sources/bpf-next/drivers/video/fbdev/savage/savagefb.h`
- Purpose: shared private header for Savage fbdev submodules; defines chip IDs/families, register constants, state structs, BCI acceleration command macros, VGA/MMIO accessors, and exported helper prototypes.
- Important symbols: `struct savagefb_par` is the central runtime object holding PCI/MMIO/video mappings, saved register state, I2C channel, pseudo-palette, acceleration function pointers, panel information, and palette cache. Helper macros like `VGArCR`, `VGAwSEQ`, `BCI_SEND`, and chip-family predicates are used pervasively by all three `.c` files.
- Dependencies/integration/risk: pulls in fb/i2c/vga headers plus local `../edid.h`; it is effectively the internal ABI for the Savage driver split. Study note: understanding `video` vs `mmio` mappings, `bci_base`/`cob_*`, and `display_type` is necessary before reading the driver core.

## `sources/bpf-next/drivers/video/fbdev/savage/savagefb_accel.c`
- Purpose: optional hardware-accelerated fbdev drawing backend for Savage using the BCI command interface.
- Important logic: `savagefb_sync()` waits for engine idle, `savagefb_copyarea()` handles overlap direction before issuing blit commands, `savagefb_fillrect()` converts logical colors to hardware colors, and `savagefb_imageblit()` accelerates only 1bpp source images while otherwise falling back to `cfb_imageblit()`.
- Dependencies/integration/risk: depends on `SavageWaitIdle`/`SavageWaitFifo` function pointers and BCI macros defined in `savagefb.h`, and is only wired when `CONFIG_FB_SAVAGE_ACCEL` is enabled. Risks are minimal validation of engine limits, clipping/width rounding in mono image blits, and reliance on pseudo-palette correctness for truecolor paths.

## `sources/bpf-next/drivers/video/fbdev/savage/savagefb_driver.c`
- Purpose: main Savage PCI framebuffer driver, covering chipset detection, MMIO/video mapping, register save/restore, mode validation/derivation, optional accel setup, DDC-driven mode selection, and PM.
- Important logic: `savage_init_fb_info()` maps PCI IDs to internal chipset families and capabilities; `savage_init_hw()` probes VRAM/MCLK/display type and sets wait/COB parameters; `savagefb_check_var()` validates modes against monspecs/modelist/panel size/memory; `savagefb_decode_var()` and `savagefb_set_par_int()` build and apply a full register image; open/release save and restore VGA plus Savage extended state.
- Dependencies/integration/risk: depends on PCI, raw VGA/MMIO access, optional I2C and accel submodules, fb mode database helpers, and heavy per-chip magic values copied from XFree86-era knowledge. Main risks are opaque register programming, error-path oddities (`fb_alloc_cmap(&info->cmap, 0, 0)` used as cleanup), partial BIOS/state assumptions, and suspend/resume correctness around MMIO re-enable and saved `pm_state`.

## `sources/bpf-next/drivers/video/fbdev/sbuslib.c`
- Purpose: shared helper library for SBUS framebuffer drivers on sparc, encapsulating common `fb_var_screeninfo` filling, mmap translation tables, SPARC-specific colormap ioctls, and compat ioctl shims.
- Important logic: `sbusfb_fill_var()` pulls width/height defaults from OF properties; `sbusfb_mmap_helper()` interprets `struct sbus_mmap_map` descriptors and remaps IOSPACE PFNs page-by-page; `sbusfb_ioctl_helper()` implements `FBIOGTYPE` and SPARC colormap get/set paths using generic `fb_set_cmap()` / `info->cmap`.
- Dependencies/integration/risk: depends on SPARC fbio ABI (`<asm/fbio.h>`), OF property helpers, `io_remap_pfn_range`, and optional compat handling. Risks are subtle ioctl struct field handling, page-wise map matching semantics that silently skip unmapped holes, and a likely typo in the `FBIOGTYPE` path storing `fb_size` into `fb_cmsize` after already writing `0` there.

## `sources/bpf-next/drivers/video/fbdev/sbuslib.h`
- Purpose: public helper header for SBUS fb drivers.
- Important symbols: `struct sbus_mmap_map`, `SBUS_MMAP_FBSIZE()`, `SBUS_MMAP_EMPTY`, helper prototypes, and `FB_DEFAULT_SBUS_OPS(__prefix)` macro family that assembles fb_ops entries for drivers implementing `__prefix_sbusfb_ioctl` / `__prefix_sbusfb_mmap`.
- Integration/study note: this header is the reuse point that lets multiple SBUS drivers share mmap/ioctl plumbing while still supplying device-specific top-level handlers. The macroized `fb_ops` contract is the key integration surface.

## `sources/bpf-next/drivers/video/fbdev/sh7760fb.c`
- Purpose: platform fbdev driver for SH7760/SH7763 LCDC, driven by board-provided register presets and mode definition in `sh7760fb_platdata`.
- Important logic: `sh7760fb_get_color_info()` decodes supported depth/mono mode from `lddfr`; `sh7760fb_set_par()` converts the chosen mode into LCDC timing/polarity/stride/DMA register values, handles optional rotation and DSTN split-buffer setup, and blanks/re-enables the panel around reprogramming; `sh7760fb_alloc_mem()` uses coherent DMA memory and enforces the controller’s DMA address mask constraint.
- Dependencies/integration/risk: depends on platform resources, SH7760 LCDC register definitions from `<asm/sh7760fb.h>`, board callbacks like `pd->blank`, and a fixed fbdev truecolor/pseudocolor model. Risks are several explicitly untested paths (rotation, grayscale, DSTN), `fix.smem_start` being set to CPU virtual address instead of DMA/physical address, IRQ/vsync completion being set up but barely used, and relatively light mode validation beyond depth decoding.
