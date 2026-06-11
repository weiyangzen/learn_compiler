## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_g450.c`
Implements G450/G550 secondary-output support, mainly TV-out control and DVI clock setup, through a `matrox_altout` instance (`matroxfb_g450_altout`, `matroxfb_g450_dvi`) registered by `matroxfb_g450_connect()`. Key visible pieces are V4L2-style control tables in `g450_controls`, CVE2 DAC register helpers (`cve2_get_reg`, `cve2_set_reg`, `cve2_set_reg10`), timing synthesis in `computeRegs()`, and PAL/NTSC register templates in `cve2_init_TVdata()`; it depends on Matrox core structs, DAC helpers, PLL helpers, `do_div`, and `matroxfb_base` output plumbing. Risks/study notes: logic is register- and constant-heavy, assumes control IDs stay sorted for `get_ctrl_id()`, and timing/PLL math uses truncating integer arithmetic with several undocumented hardware adjustments.

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_g450.h`
Small integration header that exposes `matroxfb_g450_connect()` and `matroxfb_g450_shutdown()` to the rest of the Matrox fbdev stack. Its main configuration point is `CONFIG_FB_MATROX_G`, which either declares real functions or compiles them away as no-op inline stubs; study note: this is the compile-time seam that lets callers ignore G450 support when the feature is disabled.

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_maven.c`
Implements the older external Maven TV-out path as an I2C driver plus a `matrox_altout` backend, handling PAL/NTSC/monitor modes, timing generation, and runtime controls like brightness, gamma, hue, test output, and deflicker. Important symbols are `maven_controls`, `maven_data`, low-level I2C register helpers, `matroxfb_mavenclock()`/`DAC1064_calcclock()`, large template initializers in `maven_init_TVdata()`, timing generation in `maven_compute_timming()`, and probe/remove glue via `module_i2c_driver`; dependencies include Linux I2C/SMBus, Matrox timing structs, PLL helpers, and shared `matroxfb_misc` utilities. Risks/study notes: the file mixes protocol logic with large magic register scripts, uses hardware-version branches (`MGATVO_B`/`C`), and several comments explicitly signal uncertainty, so this area is best studied alongside register traces and mode-setting call paths.

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_maven.h`
Defines the Matrox bit-banged I2C adapter wrapper used by the Maven driver, embedding `struct i2c_adapter`, `i2c_algo_bit_data`, the owning `matrox_fb_info`, and GPIO-like masks. Its integration role is structural rather than behavioral: `maven.c` recovers the parent `matrox_fb_info` via `container_of()` on this layout, so field order and presence matter for ABI within the driver family.

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_misc.c`
Provides shared Matrox utility code: RAMDAC indexed register access (`matroxfb_DAC_out/in`), fb-var to internal timing conversion (`matroxfb_var2my`), generic PLL search (`matroxfb_PLL_calcclock`), VGA register image setup/restore (`matroxfb_vgaHWinit`, `matroxfb_vgaHWrestore`), and BIOS/PInS parsing (`matroxfb_read_pins` plus `parse_pins*` families). It depends on PCI config access, MMIO helpers, unaligned accessors, architecture conditionals, and `matrox_fb_info` hardware state; integration-wise, it feeds clock limits, memory timing defaults, and CRTC programming to multiple Matrox subdrivers. Risks/study notes: BIOS parsing is format-sensitive and fallback-heavy, many chip-specific defaults are hardcoded, and `matroxfb_vgaHWinit()` mutates the passed timing structure for doublescan/interlace handling.

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_misc.h`
Public header for the shared Matrox misc helpers, exposing PLL calculation, VGA init/restore, and BIOS reading, plus an inline `PLL_calcclock()` wrapper bound to `minfo->features.pll`. It is the narrow API surface that other Matrox components include to reuse the common timing/PLL and hardware-state logic.

## `sources/bpf-next/drivers/video/fbdev/maxinefb.c`
Standalone fbdev driver for the DECstation Maxine onboard framebuffer, with fixed 1024x768x8 geometry, direct IMS332 register accessors, palette programming via `maxinefb_setcolreg()`, and simple module init/exit registration. It depends on architecture-specific machine detection (`MACH_DS5000_XX`), memory-mapped hardware addresses from `video/maxinefb.h`, and the generic fbdev core; integration is minimal because it owns a single static `fb_info`. Risks/study notes: it uses raw physical pointer dereferences, clears framebuffer memory byte-by-byte, has no runtime mode setting, and error handling is sparse by modern fbdev standards.

## `sources/bpf-next/drivers/video/fbdev/mb862xx/Makefile`
Build manifest for the Fujitsu MB862xx fbdev driver. It always builds `mb862xxfbdrv.o` and `mb862xxfb_accel.o` into `mb862xxfb.o`, and conditionally pulls in `mb862xx-i2c.o` under `CONFIG_FB_MB862XX_I2C`; study note: this shows the driver is split into core/device bring-up, 2D acceleration, and optional adapter-backed I2C support.

## `sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xx-i2c.c`
Implements a minimal hardware-backed I2C master over MB862xx controller registers, with polling-based transaction sequencing (`mb862xx_i2c_wait_event`, address/write/read helpers) and adapter registration via `mb862xx_i2c_init()/exit()`. It depends on `mb862xxfb_par` MMIO bases, register macros from `mb862xx_reg.h`, Linux I2C core types, and the shared static `mb862xx_i2c_adapter`; integration role is to expose the controller’s internal I2C bus to peripherals when the fb driver brings the device up. Risks/study notes: wait loops are unbounded, functionality advertises only `I2C_FUNC_SMBUS_BYTE_DATA` despite supporting raw `master_xfer`, and the single static adapter object suggests multi-device concurrency would be fragile.

## `sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xx_reg.h`
Central register and bitfield map for Fujitsu MB862xx/MB86297 graphics controllers, covering host, display, I2C, capture, and DRAM-control blocks. Its integration role is foundational: all MB862xx sources program hardware through these offsets and masks, so it effectively defines the binary interface to the ASIC; study note: constants distinguish Coral/Lime-era layout from Carmine-specific blocks and are essential for tracing MMIO writes in the rest of the driver.

## `sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xxfb.h`
Defines the driver-private ABI: userspace ioctls for layer-1 capture/overlay control, chip IDs and `enum gdctype`, per-board mode data, the large `mb862xxfb_par` state struct, and helper macros `inreg`/`outreg`/`pack`. It integrates the whole MB862xx subtree by tying fbdev state, PCI/platform resources, MMIO windows, I2C adapter state, and capture-layer configuration together; study note: the register macros rely on fields like `par->disp`/`par->i2c`, so understanding pointer setup in probe paths is critical.

## `sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xxfb_accel.c`
Adds 2D acceleration for supported MB862xx variants by encoding hardware FIFO command streams for copy, fill, and image blit operations, then wiring them into `fb_ops` via `mb862xxfb_init_accel()`. Key symbols are `mb862xxfb_write_fifo()`, `mb86290fb_copyarea()`, the three `imageblit` encoders for 1/8/16bpp, and `mb86290fb_fillrect()`; dependencies include the command/register definitions in `mb862xxfb_accel.h` and the MMIO macros from `mb862xxfb.h`. Risks/study notes: the FIFO writer uses a static `free` counter shared across calls, command packing is endian-sensitive, and unsupported formats fall back to software helpers.

## `sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xxfb_accel.h`
Header-only command dictionary for the MB862xx 2D engine: FIFO addresses, mode/configuration registers, operation opcodes, raster ops, and command body selectors. It is tooling-critical for understanding how `mb862xxfb_accel.c` emits binary command streams rather than programming one register at a time.

## `sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xxfbdrv.c`
Main MB862xx framebuffer driver covering mode validation, mode programming, panning, blanking, custom ioctls, sysfs register dumps, interrupts, and both platform (`CONFIG_FB_MB862XX_LIME`) and PCI (`CONFIG_FB_MB862XX_PCI_GDC`) probe/remove flows. Important symbols are `mb862xxfb_check_var`, `mb862xxfb_set_par`, `mb862xxfb_ioctl`, `mb862xxfb_init_fbinfo`, SoC/PCI init helpers (`mb862xx_gdc_init`, `coralp_init`, `carmine_init`), and driver registration in `mb862xxfb_init()`; it depends on the register map, accel/I2C helpers, OF/PCI subsystems, and fbdev core. Risks/study notes: `mb862xxfb_check_var()` appears to test pitch divisibility using `fbi->var` instead of the candidate `var`, and `mb862xxfb_ioctl()` dereferences `arg` directly for `MB862XX_L1_ENABLE`/`MB862XX_L1_CAP_CTL` instead of copying from userspace, both of which are visible correctness/safety concerns.

## `sources/bpf-next/drivers/video/fbdev/metronomefb.c`
Framebuffer driver for the Metronome E-Ink controller, built around a board-supplied hardware interface and a firmware waveform file (`metronome.wbf`). Key logic includes waveform validation/decoding in `load_waveform()`, command construction (`metronome_powerup_cmd`, `metronome_config_cmd`, `metronome_display_cmd`), deferred I/O refresh handling, and probe-time setup of VM-backed screen memory plus board-provided DMA-visible “metromem”; dependencies span platform data, firmware loading, DMA, fb deferred I/O, and board callbacks from `video/metronomefb.h`. Risks/study notes: refresh granularity is effectively whole-screen despite pageref tracking, waveform parsing is checksum/bounds sensitive, and the global `user_wfm_size` mutates the expected size table at runtime.

## `sources/bpf-next/drivers/video/fbdev/mmp/Kconfig`
Top-level configuration entry for the Marvell MMP display subsystem, gated by `CPU_PXA910 || CPU_MMP2 || COMPILE_TEST`. Its integration role is to expose one tristate `MMP_DISP` and then include the hardware, panel, and framebuffer submenus.

## `sources/bpf-next/drivers/video/fbdev/mmp/Makefile`
Top-level build file for the MMP display subsystem. It builds `mmp_disp.o` from `core.o` and always descends into `hw/`, `panel/`, and `fb/` when `CONFIG_MMP_DISP` is enabled, showing the subsystem is intentionally layered.

## `sources/bpf-next/drivers/video/fbdev/mmp/core.c`
Common framework for Marvell MMP display objects: it manages global lists of registered panels and paths, path/panel matching by name, overlay lookup, default status/modelist helpers, and path object allocation/destruction. Important symbols are `mmp_register_panel`, `mmp_unregister_panel`, `mmp_get_path`, `mmp_register_path`, `mmp_unregister_path`, and the internal `disp_lock`; integration-wise, all MMP panel, controller, and fb pieces use this module as their rendezvous layer. Risks/study notes: matching is name-string based and first-hit wins, so registration order and unique path names matter.

## `sources/bpf-next/drivers/video/fbdev/mmp/fb/Kconfig`
Kconfig entry for the MMP framebuffer frontend. It depends on `FB`, selects `FB_IOMEM_HELPERS`, defaults to `y`, and is the feature gate for building `mmpfb.o`.

## `sources/bpf-next/drivers/video/fbdev/mmp/fb/Makefile`
Simple build file that turns `mmpfb.o` on under `CONFIG_MMP_FB`. No extra conditionals are visible, so all framebuffer frontend logic lives in one translation unit.

## `sources/bpf-next/drivers/video/fbdev/mmp/fb/mmpfb.c`
Framebuffer frontend for the MMP display framework: it maps fbdev pixel formats to MMP overlay formats, selects a mode from the path’s modelist, allocates coherent framebuffer memory, and programs overlay window/address state through exported `mmp_*` helpers. Key symbols are `var_to_pixfmt`, `pixfmt_to_var`, `mmpfb_set_par`, `mmpfb_pan_display`, `modes_setup`, and `mmpfb_probe`; dependencies include `video/mmp_disp.h`, the core path/overlay framework, DMA-coherent memory, and platform-provided `mmp_buffer_driver_mach_info`. Risks/study notes: `mmpfb_check_var()` rejects 8bpp outright even though pseudocolor handling exists elsewhere, and the visible file has probe/init but no remove path, so teardown is not shown here.

## `sources/bpf-next/drivers/video/fbdev/mmp/fb/mmpfb.h`
Private header for the MMP fb frontend, defining `struct mmpfb_info` with fbdev state, backing DMA buffer, current mode/pixfmt, connected overlay/path, and pseudo-palette. It is the glue object shared across `mmpfb.c` operations and fixes the default fallback allocation size with `MMPFB_DEFAULT_SIZE`.

## `sources/bpf-next/drivers/video/fbdev/mmp/hw/Kconfig`
Hardware-controller Kconfig for the MMP subsystem. `MMP_DISP_CONTROLLER` enables the display controller backend, while `MMP_DISP_SPI` optionally enables the controller-integrated SPI master used by some panels; dependencies ensure clock/MMIO support and matching CPUs.

## `sources/bpf-next/drivers/video/fbdev/mmp/hw/Makefile`
Build file for MMP hardware support. It always builds `mmp_ctrl.o` under `CONFIG_MMP_DISP_CONTROLLER` and conditionally adds `mmp_spi.o` under `CONFIG_MMP_DISP_SPI`.

## `sources/bpf-next/drivers/video/fbdev/mmp/hw/mmp_ctrl.c`
Implements the MMP display controller backend: IRQ handling, pixel-format-to-register encoding, overlay window/address/onoff operations, path enable/disable and mode programming, controller/path defaults, and platform-device probe that registers paths into the common core. Important symbols are `fmt_to_reg`, `overlay_set_win`, `overlay_set_onoff`, `path_set_mode`, `ctrl_set_default`, `path_init`, and `mmphw_probe`; it depends on the huge register map in `mmp_ctrl.h`, clocks, IRQs, and `mmp_register_path()`. Risks/study notes: mode programming is tightly coupled to register macros and platform config bits, naming is slightly confusing in places (`dsi_rbswap` initialized from `link_config` in `path_set_mode`), and the visible driver likewise lacks an explicit remove path.

## `sources/bpf-next/drivers/video/fbdev/mmp/hw/mmp_ctrl.h`
Massive hardware definition header for the MMP controller family, containing register layouts (`struct lcd_regs`, DSI/LVDS structs), bitfield macros, path/interrupt helpers, path/controller private structs, and inline helpers to map `mmp_path`/`mmp_overlay` objects back to MMIO bases. Its integration role is central: all MMP hardware code relies on these macros to synthesize register values and choose path-specific address spaces; study note: understanding `path_regs()`, `dma_ctrl()`, and interrupt-mask macros is the key to reading `mmp_ctrl.c`.

## `sources/bpf-next/drivers/video/fbdev/mmp/hw/mmp_spi.c`
Registers the controller’s built-in SPI port as a Linux `spi_controller` and implements synchronous transmit-only message handling over LCD-controller registers. Key pieces are `lcd_spi_write()` with IRQ-polling completion, `lcd_spi_setup()` which switches I/O pad mode and SPI format, `lcd_spi_one_transfer()`, and `lcd_spi_register()`; dependencies include `mmp_ctrl.h` register definitions and the SPI core. Risks/study notes: transfers are serialized one word at a time with polling, only transmit is implemented, and the old-style `ctlr->transfer` callback reflects legacy SPI controller API usage.

## `sources/bpf-next/drivers/video/fbdev/mmp/panel/Kconfig`
Panel Kconfig for the MMP subsystem. It currently exposes only `MMP_PANEL_TPOHVGA`, gated by `SPI_MASTER`, which makes the panel stack visibly very small in this subset.

## `sources/bpf-next/drivers/video/fbdev/mmp/panel/Makefile`
Panel build file that conditionally compiles `tpo_tj032md01bw.o` when `CONFIG_MMP_PANEL_TPOHVGA` is enabled. Integration-wise, this is the only visible panel implementation for the MMP stack here.

## `sources/bpf-next/drivers/video/fbdev/mmp/panel/tpo_tj032md01bw.c`
SPI-driven active-panel driver for the TPO HVGA panel, with hardcoded init and poweroff command tables, a single advertised `mmp_mode`, and registration into the MMP core via `mmp_register_panel()`. Important symbols are `tpohvga_onoff`, `tpohvga_get_modelist`, `panel_tpohvga`, and `tpohvga_probe`; dependencies include platform data (`mmp_mach_panel_info`), SPI setup, and the MMP panel/path framework. Risks/study notes: it uses one global static `mmp_panel` instance and allocates `plat_data` without any visible remove/unregister path, so lifecycle cleanup is absent in this file.
