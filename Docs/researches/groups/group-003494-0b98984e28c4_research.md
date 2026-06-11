## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/omapfb-main.c`
- Purpose: main OMAP2/3 fbdev implementation that maps `fb_info` state onto OMAP DSS displays, overlays, VRFB-assisted rotation, framebuffer memory allocation, and platform-driver lifecycle.
- Important symbols/configuration: module params `mode`, `vram`, `rotate`, `vrfb`, `mirror`, `auto_update`, `auto_update_freq`; `omapfb_colormodes[]` is the core fbdev-to-DSS color mapping table; `omapfb_ops` defines the fbdev surface; `omapfb2_device` setup happens through `omapfb_probe()`.
- Dependencies: Linux fbdev core, DMA allocation APIs, OMAP DSS objects (`omap_dss_device`, overlays, managers), VRFB helpers from `<video/omapvrfb.h>`, and local helpers from `omapfb.h`.
- Integration role: validates fb modes (`check_fb_var`), derives physical addresses for rotation/panning (`omapfb_calc_addr`), programs overlays (`omapfb_setup_overlay` / `omapfb_apply_changes`), allocates/reallocates framebuffer memory, initializes displays, and creates sysfs hooks via `omapfb_create_sysfs()`.
- Risks: `omapfb_pan_display()` updates `fbi->var` before `omapfb_apply_changes()` and does not roll back on failure; VRFB reconfiguration notes “shouldn’t allow this when framebuffer is mmapped” but does not enforce it; `_setcolreg()` uses a hardcoded `OMAPFB_COLOR_RGB24U /* XXX */`, so palette behavior is only partially wired; many paths assume overlay/display callbacks are present and correct.
- Study notes: follow the mode path `fb_mode_to_dss_mode()` -> `check_fb_var()` -> `set_fb_fix()` -> `setup_vrfb_rotation()` -> `omapfb_apply_changes()`; the VRFB and DMA rotation offset calculators are separate and materially different.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/omapfb-sysfs.c`
- Purpose: exports per-framebuffer sysfs controls for rotation type, mirroring, overlay attachment, per-overlay rotation, backing store size, and display update mode.
- Important symbols/configuration: attributes in `omapfb_attrs[]`; mutators `store_rotate_type`, `store_mirror`, `store_overlays`, `store_overlays_rotate`, `store_size`, `store_upd_mode`.
- Dependencies: fbdev locking (`lock_fb_info`), OMAP fb core helpers (`check_fb_var`, `set_fb_fix`, `omapfb_apply_changes`, `omapfb_realloc_fbmem`), and display/update helpers.
- Integration role: this is the user-space control plane for runtime reconfiguration beyond standard fb ioctls, especially overlay routing and memory resizing.
- Risks: several stores mutate in-memory state before full validation or apply, and there is little rollback on failure; `store_overlays()` reparses comma-separated overlay ids with minimal syntax checking; `store_size()` requires overlays to be disabled and mmap count zero, so it is sensitive to concurrency and userspace mappings.
- Study notes: `get_overlay_fb()` is the ownership check preventing one overlay from backing multiple framebuffers; the file mixes fb lock, device mutex, and region rwsem patterns that matter for race analysis.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/omapfb.h`
- Purpose: internal contract for the OMAP fbdev driver family.
- Important symbols/configuration: `DBG` debug macro gated by `CONFIG_FB_OMAP2_DEBUG_SUPPORT`; `FB2OFB`; `OMAPFB_MAX_OVL_PER_FB`; core structs `omapfb2_mem_region`, `omapfb_info`, `omapfb_display_data`, `omapfb2_device`; inline helpers for display lookup, device locking, overlay enable, and memory-region locking.
- Dependencies: rwsems, DMA types, DSS public headers.
- Integration role: shared state and helper surface for `omapfb-main.c`, `omapfb-sysfs.c`, and other omitted translation units such as ioctl/update-mode handling.
- Risks: fixed-size arrays (`fbs[10]`, `displays[10]`, `overlays[10]`) constrain scalability; `fb2display()` assumes the first attached overlay defines the display; `get_display_data()` and some callers use `BUG()` on invariants instead of recoverable errors.
- Study notes: `omapfb_get_mem_region()`/`omapfb_put_mem_region()` are the central locking API; `lock_count` and `map_count` are diagnostic/runtime guards used throughout the implementation.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/vrfb.c`
- Purpose: low-level driver and exported helper library for the OMAP VRFB rotation engine.
- Important symbols/configuration: register macros `SMS_ROT_*`; global context bookkeeping via `ctx_map`, `ctxs`, `num_ctxs`, `vrfb_base`; exported APIs `omap_vrfb_request_ctx`, `omap_vrfb_release_ctx`, `omap_vrfb_setup`, `omap_vrfb_map_angle`, `omap_vrfb_min_phys_size`, `omap_vrfb_max_height`, `omap_vrfb_adjust_size`, `omap_vrfb_supported`, `omap_vrfb_restore_context`.
- Dependencies: platform resources, `request_mem_region`/`release_mem_region`, ioremap APIs, and the public `struct vrfb` definition from `<video/omapvrfb.h>`.
- Integration role: supplies the rotation context allocation and address-space translation used by OMAP fbdev when `rotation_type == OMAP_DSS_ROT_VRFB`.
- Risks: only 2-byte and 4-byte pixel sizes are accepted in `omap_vrfb_setup()` and other cases `BUG()`; context availability is global and limited; `omap_vrfb_request_ctx()` reserves four virtual views per context, so failures can be resource-fragmentation sensitive.
- Study notes: YUV modes are treated specially by doubling `bytespp` and halving width before programming; the “extra physical size” helpers explain why VRFB buffers need more backing memory than plain linear framebuffers.

## `sources/bpf-next/drivers/video/fbdev/p9100.c`
- Purpose: minimal fbdev driver for the P9100 framebuffer on SBus/OF systems.
- Important symbols/configuration: `p9100_ops`; hardware register layout in `struct p9100_regs`; palette write path `p9100_setcolreg()`; blanking path `p9100_blank()`; SBus mmap/ioctl shims `p9100_sbusfb_mmap()` and `p9100_sbusfb_ioctl()`.
- Dependencies: OF/platform resources, SBus helpers from `sbuslib.h`, fbdev core, and IBM RGB528-style RAMDAC register accesses.
- Integration role: provides a fixed 8bpp pseudocolor framebuffer, with mmap/ioctl behavior intentionally made to resemble a `cg3`.
- Risks: probe assumes specific resource indexing (`resource[0]` regs, `resource[2]` framebuffer); only the 8bpp pseudocolor path is really implemented even though comments reference other pixel sizes; no special synchronization beyond a spinlock around palette/blank registers.
- Study notes: `FB_DEFAULT_SBUS_OPS(p9100)` fills most generic ops; `p9100_init_fix()` and `sbusfb_fill_var()` derive user-visible mode data from firmware properties.

## `sources/bpf-next/drivers/video/fbdev/platinumfb.c`
- Purpose: PowerMac “platinum” framebuffer driver that selects a Macintosh video mode, programs timing/DAC registers, and exposes a legacy fbdev interface.
- Important symbols/configuration: boot-time defaults `default_vmode`/`default_cmode`; private state `struct fb_info_platinum`; mode selection path `platinum_var_to_par()`; hardware programming via `platinum_set_hardware()` and `set_platinum_clock()`; monitor detection via `read_platinum_sense()`.
- Dependencies: `macmodes.h`, `platinumfb.h` timing tables, NVRAM helpers, OF resource APIs, and direct MMIO/DAC accessors.
- Integration role: bridges Macintosh mode abstractions (`mac_var_to_vmode`, `mac_vmode_to_var`) to the Platinum controller’s hardcoded register tables.
- Risks: large amounts of magic register programming and fixed physical assumptions such as `cmap_regs_phys = 0xf301b000`; probe failure cleanup is asymmetric and can leak reserved regions; VRAM sizing is done by destructive probe writes into framebuffer banks.
- Study notes: startup policy is NVRAM mode if valid, otherwise monitor-sense fallback, then reduced color depth until the mode fits detected VRAM; `platinumfb_set_par()` adjusts framebuffer base and line length using table-specific offsets.

## `sources/bpf-next/drivers/video/fbdev/platinumfb.h`
- Purpose: hardware description and timing table header for `platinumfb`.
- Important symbols/configuration: register structs `cmap_regs`, `preg`, `platinum_regs`; timing payload `struct platinum_regvals`; per-mode tables `platinum_reg_init_*`, registry array `platinum_reg_init[]`, and `vmode_attrs[]`; divider constants `DIV2`, `DIV4`, `DIV8`, `DIV16`.
- Dependencies: the header expects `VMODE_*`, `CMODE_*`, and `VMODE_MAX` definitions from the including driver context.
- Integration role: acts as the board-specific ROM replacement: it encodes pixel clocks, pitches, offsets, DAC control, and register images for every supported mode.
- Risks: data is mutable rather than `const`; several entries are explicitly approximate or duplicated, e.g. mode 9 is copied from mode 10 and two 1024x768@75 variants exist; correctness depends entirely on these tables matching the hardware.
- Study notes: `fb_offset`, `pitch[]`, `offset[]`, `mode[]`, and `clock_params[][]` are consumed directly by `platinum_set_hardware()` and `set_platinum_clock()`.

## `sources/bpf-next/drivers/video/fbdev/pm2fb.c`
- Purpose: full PCI fbdev driver for Permedia2/Permedia2V/TVP4020 boards with mode setting, acceleration, cursor support, and palette programming.
- Important symbols/configuration: module/boot params `mode_option`, `lowhsync`, `lowvsync`, `noaccel`, `nomtrr`, `hwcursor`; private state `struct pm2fb_par`; hardware helpers `pm2_RD/WR`, RDAC accessors, FIFO waiting; mode paths `pm2fb_check_var()` and `pm2fb_set_par()`; accel ops `pm2fb_fillrect/copyarea/imageblit`; cursor ops `pm2fb_cursor()`.
- Dependencies: PCI, `video/permedia2.h`, fb modedb, write-combining APIs, optional CVision-specific memory defaults from `cvisionppc.h`.
- Integration role: this is a self-contained accelerated framebuffer stack for several closely related chips, including register reset, PLL programming, and aperture endian handling.
- Risks: `pm2fb_fix` is global mutable state, which matches the comment that multi-board support is not really handled; many command paths spin in FIFO wait loops; 24bpp has special-case aperture/render logic and is the most fragile path; no explicit serialization protects acceleration and cursor MMIO writes.
- Study notes: probe stashes `MEM_CONTROL`, `BOOT_ADDRESS`, and `MEM_CONFIG` so reset can restore a sane board state; endianness handling is split between aperture byte swapping and 24bpp color-order changes.

## `sources/bpf-next/drivers/video/fbdev/pm3fb.c`
- Purpose: PCI fbdev driver for 3DLabs Permedia3 with MMIO mode programming, acceleration, hardware cursor, and DAC clock setup.
- Important symbols/configuration: module/boot params `mode_option`, `noaccel`, `nomtrr`, `hwcursor`; private state `struct pm3_par`; engine helpers `PM3_READ_REG`, `PM3_WRITE_REG`, `PM3_WAIT`, `PM3_WRITE_DAC_REG`; accel init `pm3fb_init_engine()` and mode writer `pm3fb_write_mode()`.
- Dependencies: PCI, `video/pm3fb.h`, fb modedb, write-combining APIs.
- Integration role: similar in shape to `pm2fb`, but with PM3-specific 2D engine setup, memory-size probing, and DAC programming.
- Risks: `pm3fb_fix` is global mutable state; `pm3fb_size_memory()` probes VRAM by writing patterns across the aperture and relies on wraparound behavior; probe/remove do not call `pci_disable_device()`, unlike `pm2fb`; accelerated ops are unsynchronized MMIO sequences.
- Study notes: `pm3fb_check_var()` normalizes channel layouts for 8/16/32bpp, while `pm3fb_write_mode()` handles sync inversion quirks called out for Oxygen VX1-class boards.

## `sources/bpf-next/drivers/video/fbdev/pmag-aa-fb.c`
- Purpose: TurboChannel PMAG-AA framebuffer driver for a fixed 1280x1024 monochrome-style display with Bt455 colormap and Bt431 hardware cursor support.
- Important symbols/configuration: fixed mode structs `aafb_defined` and `aafb_fix`; private state `struct aafb_par`; fb ops `aafb_blank()` and `aafb_cursor()`.
- Dependencies: TurboChannel bus, `bt455.h`, `bt431.h`, fbdev fixed-I/O helpers.
- Integration role: very small fixed-function driver that maps the card, initializes cursor/color hardware, and registers a framebuffer with no runtime mode-setting logic.
- Risks: the visual/model is unusual (`FB_VISUAL_MONO10` with 8-bit storage and mostly grayscale semantics); there is no `setcolreg()` path, so palette control is intentionally minimal; mapping arithmetic for `bt455`/`bt431` depends on the fixed card layout.
- Study notes: blanking is implemented by writing a single Bt455 colormap entry; cursor colors are encoded through overlay/cmap slots rather than a general palette API.

## `sources/bpf-next/drivers/video/fbdev/pmag-ba-fb.c`
- Purpose: TurboChannel PMAG-BA 8bpp color framebuffer driver with BT459 palette programming.
- Important symbols/configuration: fixed mode `pmagbafb_defined`, fixed layout `pmagbafb_fix`, private state `struct pmagbafb_par`, DAC helpers `dac_write/dac_read`, palette path `pmagbafb_setcolreg()`.
- Dependencies: TurboChannel bus, `video/pmag-ba-fb.h`, MMIO byte accessors, fbdev cmap allocation.
- Integration role: fixed-resolution pseudocolor framebuffer with minimal control surface, suitable for console/legacy userspace.
- Risks: no blanking, panning, or general cursor API; hardware cursor is only disabled once at probe with `pmagbafb_erase_cursor()`; correctness depends on the fixed memory map and BT459 sequencing barriers.
- Study notes: probe allocates a full 256-entry cmap, maps MMIO and framebuffer separately, and uses `get_device()`/`put_device()` around registration lifetime.

## `sources/bpf-next/drivers/video/fbdev/pmagb-b-fb.c`
- Purpose: TurboChannel PMAGB-B “Smart Frame Buffer” driver that reads live timing parameters from hardware and exposes a fixed 8bpp pseudocolor framebuffer.
- Important symbols/configuration: private state `struct pmagbbfb_par` with oscillator measurements `osc0`/`osc1`; helpers `sfb_write/read`, `dac_write/read`, `gp0_write`; runtime initialization in `pmagbbfb_screen_setup()` and `pmagbbfb_osc_setup()`.
- Dependencies: TurboChannel bus, `video/pmagb-b-fb.h`, BT459 register model, delay/polling APIs.
- Integration role: unlike the other DEC TC drivers here, it derives visible mode timings and pixel clock from controller registers and oscillator counting instead of hardcoding a full mode.
- Risks: oscillator detection uses polling loops and heuristic matching against a fixed frequency table; framebuffer base comes from `SFB_REG_VID_BASE`, so visible memory is a window into the mapped aperture rather than the whole region; there is no validation beyond basic register reads.
- Study notes: the driver measures both oscillators relative to TC bus speed, picks whether `osc1` is materially distinct, programs `pixclock` from the selected source, and reports both measured frequencies in logs.
