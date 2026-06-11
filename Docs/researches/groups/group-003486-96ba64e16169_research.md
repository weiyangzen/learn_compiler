## `sources/bpf-next/drivers/video/fbdev/i810/i810_accel.c`
- Purpose: Intel 810/815 fbdev acceleration path. It wraps BLT engine ringbuffer programming for `fillrect`, `copyarea`, `imageblit`, sync, front-buffer pan/load, and ring initialization.
- Important symbols: `i810fb_rop[]` maps fb ROPs to hardware ROPs; `PUT_RING` appends dwords to the instruction ring; `wait_for_space()` and `wait_for_engine_idle()` are the core lockup detectors; `source_copy_blit()`, `color_blit()`, and `mono_src_copy_imm_blit()` encode specific BLT packets.
- Dependencies: relies on MMIO helpers/macros from `i810_regs.h`/`i810.h`, runtime state in `struct i810fb_par`, and generic fb fallbacks `cfb_*` when accel is disabled, locked up, or unsupported (`depth == 4` for several ops).
- Integration role: `i810fb_set_par()` in `i810_main.c` enables the accel flags; public entry points here are wired into `fb_ops`. `i810fb_load_front()` is used by panning.
- Risks/study notes: all waits are polling loops; on lockup the code permanently marks `LOCKUP` and degrades `pixmap.scan_align`. BLTs use framebuffer physical addresses (`smem_start`) directly. `i810fb_imageblit()` has hand-rolled bitmap padding/alignment logic worth re-checking when debugging glyph corruption.

## `sources/bpf-next/drivers/video/fbdev/i810/i810_dvt.c`
- Purpose: discrete timing path for i810, driven by a large static `std_modes[]` table of hardware register presets and watermark values.
- Important symbols: `std_modes[]` contains full `struct mode_registers` presets; `round_off_xres()` and `round_off_yres()` quantize requests to fixed 4:3 modes; `i810fb_find_best_mode()` chooses a table entry; `i810fb_encode_registers()` and `i810fb_fill_var_timings()` translate between fb vars and register presets.
- Dependencies: shares `struct mode_registers`, `struct i810fb_par`, and fb timing types from the main driver headers.
- Integration role: selected when `IS_DVT` is true in `i810_main.h` (that is, when GTF support is not compiled in). `decode_var()` in `i810_main.c` calls these helpers.
- Risks/study notes: `i810fb_find_best_mode()` ignores `yres` and only keys on horizontal register shape plus pixclock, so mode selection is coarse. Its `diff` handling is suspicious for entries with `std_modes[i].pixclock > pixclock`. In `i810fb_fill_var_timings()`, `if (~(std_modes[mode].msr & ...))` looks logically wrong and likely always sets sync flags.

## `sources/bpf-next/drivers/video/fbdev/i810/i810_gtf.c`
- Purpose: non-discrete timing path using computed VGA register fields plus watermark lookup tables derived from XFree86.
- Important symbols: `i810_wm_*_*[]` tables map pixel-clock buckets to FIFO/watermark register values; `i810fb_encode_registers()` computes CRTC fields from `fb_var_screeninfo`; `i810_get_watermark()` chooses the nearest watermark entry by clock and memory frequency.
- Dependencies: uses MMIO access to read `CR11` for reserved bits, and shares fb/par/register structs with the rest of the i810 driver.
- Integration role: selected when `CONFIG_FB_I810_GTF` is enabled; `i810_main.c` uses this implementation through the common prototypes in `i810_main.h`.
- Risks/study notes: `round_off_xres()`, `round_off_yres()`, and `i810fb_fill_var_timings()` are empty here, so validation/normalization must come from elsewhere. Watermark selection uses nearest frequency, not ceiling/floor semantics. Timing math is integer-only and tightly coupled to VGA register encodings.

## `sources/bpf-next/drivers/video/fbdev/i810/i810_main.c`
- Purpose: main Intel 810/815 PCI fbdev driver. It handles PCI/resource setup, AGP-backed framebuffer allocation, mode validation/programming, palette/DAC management, cursor support, fb hooks, and suspend/resume.
- Important symbols/configuration: module/boot params (`vram`, `voffset`, `bpp`, `xres`, `yres`, `accel`, `mtrr`, `sync`, `extvga`, `dcolor`, `ddc3`, `mode_option`); PCI ID table `i810fb_pci_tbl`; state-save/restore helpers (`i810_save_*`, `i810_restore_*`); mode pipeline (`i810_round_off()`, `i810_check_params()`, `decode_var()`, `i810fb_set_par()`).
- Dependencies: deep use of fbdev core, PCI, AGP, VGA save/restore helpers, optional I2C/DDC support, and timing/watermark backends from `i810_dvt.c` or `i810_gtf.c`. MMIO register constants come from `i810_regs.h`.
- Integration role: owns `fb_ops`, wires in accel functions from `i810_accel.c`, allocates the AGP ring/cursor heaps, chooses initial modes from EDID/modelists/boot options, and exposes the device as `i810fb`.
- Risks/study notes: this is legacy hardware code with extensive raw register sequencing and shared global module parameters. Power management unbinds/rebinds AGP memory. `i810fb_setcolreg()` has special DirectColor handling and also populates `pseudo_palette`; color bugs often cross this path and the DAC programming path. `i810fb_check_var()` hard-disables interlace/doublescan in some configurations.

## `sources/bpf-next/drivers/video/fbdev/i810/i810_main.h`
- Purpose: shared interface for the i810 fbdev submodules.
- Important symbols: common timing/accel prototypes; `flush_cache()` as `wbinvd` on x86; `IS_DVT` compile-time selector choosing discrete timings unless `CONFIG_FB_I810_GTF` is enabled.
- Dependencies: ties together `i810_main.c`, timing backends, accel code, and optional I2C helpers.
- Integration role: central boundary between the monolithic main driver and the timing/accel helpers.
- Risks/study notes: `flush_cache()` is a full cache write-back/invalidate and is expensive/global. `IS_DVT` is inverted relative to `CONFIG_FB_I810_GTF`, so the name can mislead while tracing build-time behavior.

## `sources/bpf-next/drivers/video/fbdev/i810/i810_regs.h`
- Purpose: register and I/O port map for Intel 810/815 graphics/VGA blocks.
- Important symbols: MMIO offsets for rings, interrupts, clocks, overlay, display, cursor, and VGA register indices; these are the raw ABI that all i810 submodules program.
- Dependencies: included everywhere in the i810 driver stack.
- Integration role: hardware contract layer. The rest of the driver uses these constants rather than open-coded offsets.
- Risks/study notes: this is all magic-number territory; correctness depends on exact offsets and bit semantics from the PRM. There is at least one suspicious name typo (`BRO1` vs expected `BR01`), though it is harmless if unused.

## `sources/bpf-next/drivers/video/fbdev/imsttfb.c`
- Purpose: PCI fbdev driver for IMS TwinTurbo boards, supporting IBM and TI TVP RAMDAC variants, mode programming, palette control, simple acceleration, and some low-level ioctls.
- Important symbols/configuration: large register enums for the display controller and both RAMDACs; `struct imstt_regvals` plus preset mode tables; `compute_imstt_regvals_*()` and `set_imstt_regvals_*()` for timing/DAC programming; fb hooks `imsttfb_check_var()`, `imsttfb_set_par()`, `imsttfb_fillrect()`, `imsttfb_copyarea()`, and `imsttfb_ioctl()`.
- Dependencies: fbdev core, PCI, optional Open Firmware and PowerMac NVRAM/macmodes glue, and direct MMIO mappings for framebuffer/controller/DAC windows.
- Integration role: self-contained driver that chooses RAMDAC-specific init paths, fills `fb_ops`, maps resources in `imsttfb_probe()`, and registers the framebuffer.
- Risks/study notes: `imsttfb_ioctl()` exposes raw register access to userspace, which is powerful but dangerous. The disabled hardware cursor block (`#if 0`) suggests incomplete/abandoned functionality. Mode programming is mostly table-driven with many fixed literals; regressions will usually be hardware-specific.

## `sources/bpf-next/drivers/video/fbdev/imxfb.c`
- Purpose: Freescale i.MX1/i.MX21 LCD controller fbdev driver with devicetree-driven mode selection, DMA-backed framebuffer allocation, palette handling, and LCD power/contrast hooks.
- Important symbols/configuration: LCDC register offsets/bitfields; `struct imx_fb_videomode` adds controller PCR metadata to `fb_videomode`; `struct imxfb_info` carries clocks, regulator, mode list, and controller state; `imxfb_check_var()` computes `PCR_PCD`/pixel format from DT and clock rate; `imxfb_activate_var()` writes controller registers.
- Dependencies: platform bus, DT display timing parsing, clocks, regulator, DMA API, lcd class device, fbdev core.
- Integration role: one-mode fb driver for on-chip LCDC. Probe reads a `display` phandle, allocates WC framebuffer memory, initializes fb info, registers a `lcd_device`, and enables the controller.
- Risks/study notes: `imxfb_check_var()` largely overwrites the requested mode with the DT/native mode; this is not a general multi-mode driver. No interrupt/error recovery is implemented even though underrun/status bits are defined. Panel type affects both RGB layout and acceptable left-margin encoding.

## `sources/bpf-next/drivers/video/fbdev/kyro/Makefile`
- Purpose: build glue for the Kyro/STG4000 fbdev driver.
- Important symbols/configuration: `obj-$(CONFIG_FB_KYRO) += kyrofb.o` and the component object list `STG4000Ramdac.o STG4000VTG.o STG4000OverlayDevice.o STG4000InitDevice.o fbdev.o`.
- Dependencies: Kconfig symbol `CONFIG_FB_KYRO`.
- Integration role: assembles the helper modules into one linked framebuffer driver object.
- Risks/study notes: object ordering matters only insofar as it reflects the driver’s internal split; no special build logic is present.

## `sources/bpf-next/drivers/video/fbdev/kyro/STG4000InitDevice.c`
- Purpose: low-level STG4000 core initialization, especially SDRAM setup and PLL programming.
- Important symbols: fixed SDRAM constants; `InitSDRAMRegisters()` chooses SDRAM timing from subsystem ID and chip revision; `ProgramClock()` searches PLL `F/R/OD` values under VCO constraints; `SetCoreClockPLL()` resets blocks and pushes PLL config through PCI config space.
- Dependencies: STG register access macros from `STG4000Reg.h`, PCI config access, and exported clock helpers declared in `STG4000Interface.h`.
- Integration role: called during Kyro probe/remove to stabilize core clocks and memory timings before/after mode setup.
- Risks/study notes: heavy reliance on encoded subsystem-ID bits for memory type/speed. `OS_DELAY()` is a pure busy loop. The PLL search is integer/fixed-point and optimized for “good enough” scoring rather than exhaustive minimization.

## `sources/bpf-next/drivers/video/fbdev/kyro/STG4000Interface.h`
- Purpose: shared interface for the Kyro/STG4000 helper modules.
- Important symbols: declarations for RAMDAC init, VTG control, overlay control, and PLL/core-clock helpers.
- Dependencies: `video/kyro.h` for timing/ioctl structs and `struct pci_dev`; `STG4000REG` is expected from `STG4000Reg.h`.
- Integration role: decouples `fbdev.c` from the hardware helper implementations.
- Risks/study notes: small but central header; tracing overlay/video-mode behavior generally starts here to find the relevant helper implementation.

## `sources/bpf-next/drivers/video/fbdev/kyro/STG4000OverlayDevice.c`
- Purpose: STG4000 overlay engine programming, including surface creation, blending mode, scaling/decimation, and viewport setup.
- Important symbols: global overlay state `ovlWidth/ovlHeight/ovlStride/ovlLinear`; `ResetOverlayRegisters()`, `CreateOverlaySurface()`, `SetOverlayBlendMode()`, `EnableOverlayPlane()`, `SetOverlayViewPort()`; `adwDecim8[]` is the vertical decimation pattern table.
- Dependencies: raw STG register macros and overlay enums from `STG4000Reg.h`.
- Integration role: used by Kyro fb ioctl paths to create a single overlay surface and place/scale it on screen.
- Risks/study notes: file-scope globals make this non-reentrant and effectively single-device. `SetOverlayViewPort()` is dense integer math with clipping/decimation interactions; it is the main place to inspect overlay placement bugs. In `CreateOverlaySurface()`, the planar UV width expression for odd widths is suspicious due to operator precedence and may fail to round up correctly.

## `sources/bpf-next/drivers/video/fbdev/kyro/STG4000Ramdac.c`
- Purpose: RAMDAC/primary-surface setup for STG4000, including pixel format, primary surface geometry, DAC PLL, cursor defaults, and stream on/off control.
- Important symbols: `InitialiseRamdac()`, `DisableRamdacOutput()`, `EnableRamdacOutput()`, plus global `STG_PIXEL_BUS_WIDTH` and `REF_CLOCK`.
- Dependencies: `ProgramClock()` from the init module, STG register macros, and `video/kyro.h` timing data supplied indirectly through callers.
- Integration role: invoked from Kyro mode-set flow before VTG programming.
- Risks/study notes: only 16 and 32 bpp are supported here. Primary-size programming assumes stride equals visible width. DAC enable/disable is just a stream-control bit toggle, so higher-level code must sequence it carefully around timing changes.

## `sources/bpf-next/drivers/video/fbdev/kyro/STG4000Reg.h`
- Purpose: register layout, bit helpers, and small enums for the STG4000/Kyro hardware blocks.
- Important symbols: `STG_WRITE_REG`/`STG_READ_REG`; bit-clearing macros; enums for LUT usage, primary pixel format, overlay blend mode, and overlay pixel format; giant `STG4000REG` struct defining MMIO register layout.
- Dependencies: kernel MMIO helpers when building in-kernel.
- Integration role: this is the hardware ABI layer shared by all Kyro helper modules.
- Risks/study notes: several macros mutate caller-local variables named `tmp`/`usTemp`, which is brittle and easy to misuse. `CLEAR_BITS_FRM_TO` loops one bit at a time instead of using masks. The giant C struct assumes exact register spacing and 32-bit alignment.

## `sources/bpf-next/drivers/video/fbdev/kyro/STG4000VTG.c`
- Purpose: vertical/horizontal timing generator control for STG4000.
- Important symbols: `DisableVGA()`, `StopVTG()`, `StartVTG()`, and `SetupVTG()`; the latter converts `struct kyrofb_info` timing fields into DAC horizontal/vertical timing registers and sync polarity bits.
- Dependencies: `video/kyro.h` for timing fields and `STG4000Reg.h` for register access.
- Integration role: called after RAMDAC init in the Kyro mode-set path to program active timings, then start sync generation.
- Risks/study notes: `SetupVTG()` includes a hardcoded margin adjustment for 640x480 at 60/72 Hz, indicating hardware-specific tuning. Timing values are trusted; there is no internal validation.

## `sources/bpf-next/drivers/video/fbdev/kyro/fbdev.c`
- Purpose: top-level Kyro/STG4000 PCI framebuffer driver, including mode database, mode setting, pseudo-palette management, and overlay ioctls.
- Important symbols/configuration: `kyro_modedb[]` VESA timings; global `deviceInfo`; module options `mode_option`, `nopan`, `nowrap`, `nomtrr`; helpers `kyro_dev_video_mode_set()`, `kyro_dev_overlay_create()`, `kyro_dev_overlay_viewport_set()`; fb hooks `kyrofb_check_var()`, `kyrofb_set_par()`, `kyrofb_setcolreg()`, `kyrofb_ioctl()`.
- Dependencies: PCI, fbdev core, `video/kyro.h` ioctl/timing structs, and the STG4000 helper modules.
- Integration role: maps VRAM/MMIO, initializes the core PLL, chooses a video mode, clears VRAM, registers the framebuffer, and exposes overlay control via custom ioctls.
- Risks/study notes: `deviceInfo` is global, so multi-card behavior would be unsafe. Overlay support is a singleton per device reset/mode-set. `kyrofb_check_var()` depends on timing fields already derived into `struct kyrofb_info`, so understanding mode validation requires following `fb_find_mode()` and `kyrofb_set_par()` together.

## `sources/bpf-next/drivers/video/fbdev/leo.c`
- Purpose: SBUS framebuffer driver for Sun LEO hardware, with palette updates, blanking, mmap/ioctl support, and hardware setup to coexist with generic cfb drawing.
- Important symbols: MMIO offset constants for multiple LEO subspaces; local MMIO struct overlays (`leo_cursor`, `leo_lx_krn`, `leo_ld_ss0`, etc.); `leo_switch_from_graph()` reprograms drawing state for software fb ops; `leo_setcolreg()`, `leo_blank()`, `leo_init_wids()`, `leo_init_hw()`.
- Dependencies: platform/OF/SBUS infrastructure and helper routines from `sbuslib.h`.
- Integration role: probe maps several discontiguous hardware regions, initializes WID/CLUT state, sets up the screen buffer, registers fb ops, and relies on SBUS helper macros for mmap/ioctl plumbing.
- Risks/study notes: palette updates and blanking serialize on a spinlock and wait for hardware progress bits with busy polling. `leo_pan_display()` is not true panning; it is effectively a guard that also reestablishes software drawing state. The driver assumes fixed mapping sizes such as `0x800000` for framebuffer RAM.
