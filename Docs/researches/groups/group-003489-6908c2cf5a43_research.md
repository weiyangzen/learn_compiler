## `sources/bpf-next/drivers/video/fbdev/n411.c`
- Purpose: tiny board-specific glue module for the N411/Hecuba Apollo EPD kit. It does not implement framebuffer logic itself; it instantiates a `platform_device` named `hecubafb` and passes board callbacks plus module-supplied I/O port addresses.
- Important symbols: global module params `dio_addr`, `cio_addr`, `c2io_addr`, `splashval`, `nosplash`; callback set `n411_set_ctl`, `n411_get_ctl`, `n411_set_data`, `n411_wait_for_ack`; board descriptor `n411_board`; init flow `n411_init_control()` then `n411_init_board()`.
- Dependencies: hard dependency on `<video/hecubafb.h>` ABI and its bits/commands such as `HCB_*` and `APOLLO_*`; direct legacy port I/O via `outb()/inb()`; runtime `request_module("hecubafb")`.
- Integration role: exposes the board transport expected by the generic `hecubafb` driver. `platform_device_add_data()` transfers `struct hecuba_board` so the generic driver can call back into this low-level GPIO/parallel-port implementation.
- Risks: no explicit port reservation is visible here; a single global `ctl` byte means effectively one-device state; ACK polling is fixed at 500 microseconds with only a log on timeout; comments and polarity handling are easy to misread because “state” values invert some hardware bits.
- Study notes: trace handshake semantics around `HCB_CD_BIT`, `HCB_DS_BIT`, `HCB_ACK_BIT`; confirm whether ACK-low/high comments match the actual branch logic; useful as an example of old fbdev “board driver + generic core” split.

## `sources/bpf-next/drivers/video/fbdev/neofb.c`
- Purpose: full PCI fbdev driver for NeoMagic chips, handling mode validation/programming, panel detection/centering/stretching, MMIO/VRAM mapping, blanking, panning, colormap, and optional acceleration on NM2200+.
- Important symbols/config: module params `internal`, `external`, `libretto`, `nostretch`, `nopciburst`, `mode_option`; BIOS mode lookup tables `bios8/16/24`; mode/clock helpers `neoFindMode()`, `neoCalcVCLK()`, `vgaHWInit()`; lifecycle `neofb_probe()`, `neo_map_mmio()`, `neo_scan_monitor()`, `neo_init_hw()`, `neo_map_video()`, `register_framebuffer()`.
- Dependencies: fbdev core, PCI, VGA helper API (`vga_wcrt`, `save_vga`, etc.), `video/neomagic.h` register/struct definitions, optional Toshiba SMM backlight path under `CONFIG_TOSHIBA`, generic software fallbacks `cfb_*`.
- Integration role: owns hardware mode setting and exposes `fb_ops` with open/release, `fb_check_var`, `fb_set_par`, blank, pan, and acceleration dispatch. It preserves/restores VGA state across opens and picks acceleration only for later chip generations.
- Risks: extensive raw register programming with many chipset-specific masks; multiple “FIXME/NOT_DONE/guessed values” paths, especially 32bpp; monitor/panel logic is heuristic and can reject modes that might work externally; some delays are hard-coded (`mdelay(200)`); resource cleanup is manual and easy to regress.
- Study notes: the main control path is `neofb_check_var()` -> `neofb_set_par()`; acceleration is isolated in `neo2200_*`; panel policy lives in `neo_scan_monitor()` plus the `PanelDispCntl*` fields; `fb_find_mode()` result is constrained by detected panel size and VRAM.

## `sources/bpf-next/drivers/video/fbdev/nvidia/Makefile`
- Purpose: build composition for the `nvidiafb` driver.
- Important symbols/config: `obj-$(CONFIG_FB_NVIDIA) += nvidiafb.o`; core object list `nvidia.o nv_hw.o nv_setup.o nv_accel.o nv_of.o`; optional pieces `nv_i2c.o` under `CONFIG_FB_NVIDIA_I2C` and `nv_backlight.o` under `CONFIG_FB_NVIDIA_BACKLIGHT`.
- Dependencies: Kbuild config symbols control feature surface and which helper translation units participate in the final module/built-in object.
- Integration role: shows the driver is split into main probe/modeset code, hardware-state programming, setup/detection, acceleration, Open Firmware EDID probing, and optional I2C/backlight helpers.
- Risks: feature availability is compile-time gated, so source-level behavior changes materially with config; analysis of runtime paths must account for these optional objects and the corresponding stubs in headers.
- Study notes: use this file together with `nv_proto.h` to understand which translation unit owns which subsystem.

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_accel.c`
- Purpose: hardware acceleration engine for `nvidiafb`, centered on DMA push-buffer command submission for blits, fills, mono expansion, synchronization, and graphics object reset.
- Important symbols: lockup handling `nvidiafb_safe_mode()`, sync primitives `NVFlush()`, `NVSync()`, DMA ring helpers `NVDmaKickoff()`, `NVDmaWait()`, state setters `NVSetPattern()`, `NVSetRopSolid()`, `NVSetClippingRectangle()`, initialization `NVResetGraphics()`, exported fb hooks `nvidiafb_copyarea/fillrect/imageblit/sync`.
- Dependencies: heavy reliance on `nv_local.h` DMA macros, `nv_dma.h` method offsets/formats, `struct nvidia_par` DMA bookkeeping fields, and generic `cfb_*` fallbacks.
- Integration role: enabled from `nvidia.c:nvidiafb_set_par()` when `var.accel_flags` is set. It programs object state once, then services framebuffer ops by writing DMA methods into VRAM-backed command space.
- Risks: busy-wait loops use very large countdowns and only fail into “safe mode” after potential stalls; fallback behavior changes `pixmap.scan_align` and disables accel after lockup; `NVCopyROP` arrays are declared size 16 but visibly initialize only copy/invert slots, so valid `rop` assumptions matter; mono expansion depends on bit-reversal/endian helpers and exact padding.
- Study notes: `NVResetGraphics()` is the anchor for understanding command object setup; command submission flows through `NVDmaStart/NVDmaNext`; lockup mitigation is intentionally coarse and favors falling back to software rendering.

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_backlight.c`
- Purpose: optional backlight control for flat-panel NVIDIA devices via the Linux backlight subsystem.
- Important symbols: brightness range constants `MIN_LEVEL`, `MAX_LEVEL`, `LEVEL_STEP`; scaler `nvidia_bl_get_level_brightness()`; hardware write path `nvidia_bl_update_status()`; exported lifecycle `nvidia_bl_init()` / `nvidia_bl_exit()`.
- Dependencies: `struct nvidia_par` fields `FlatPanel`, `fpSyncs`, register blocks `PMC`, `PCRTC0`, `PRAMDAC`; fb core `bl_curve`; optional PowerMac gating under `CONFIG_PMAC_BACKLIGHT`.
- Integration role: `nvidia.c` calls init/remove only when module parameter `backlight` is enabled. It registers a `backlight_device`, installs a default curve, and maps user brightness changes to GPU register writes.
- Risks: hardware limits are described as guessed/safe rather than authoritative; unregister path assumes `info->bl_dev` is valid; update path returns success even when panel is absent; direct register writes have no locking visible here.
- Study notes: brightness value stored in `PMC 0x10F0` uses upper 16 bits as level and bit 31 as backlight enable; `fpcontrol` sync bits are restored from `par->fpSyncs` when brightness is nonzero.

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_dma.h`
- Purpose: register/method constant header for NVIDIA 2D DMA objects plus submission helper field macros.
- Important symbols: method bases like `SURFACE_FORMAT`, `ROP_SET`, `PATTERN_*`, `CLIP_*`, `BLIT_*`, `RECT_*`, `RECT_EXPAND_*`, `STRETCH_BLIT_*`; depth selectors for 8/16/24-bit paths.
- Dependencies: consumed directly by `nv_accel.c`; naming mirrors hardware FIFO method addresses rather than Linux abstractions.
- Integration role: documents the command ABI that `NVResetGraphics()` and subsequent accel ops push into the DMA ring.
- Risks: many `15:0`-style token macros are documentation-style placeholders, not C values; duplicate macro name `STRETCH_BLIT_CLIP_POINT` appears twice; misuse outside the intended pattern can silently compile incorrectly.
- Study notes: treat this as a hardware method map, not a general-purpose bitfield library; the operative constants for current code paths are mainly surface, ROP, pattern, clip, blit, solid rect, and two-color expand.

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_hw.c`
- Purpose: low-level NVIDIA hardware-state engine: lock/unlock, cursor visibility, FIFO arbitration calculation, PLL clock synthesis, extended state calculation/load/unload, PRAMIN/PGRAPH/PFIFO bring-up, and start-address programming.
- Important symbols: `NVLockUnlock()`, `NVShowHideCursor()`, arbitration families `nv4CalcArbitration()`, `nv10CalcArbitration()`, `nForceUpdateArbitrationSettings()`, clock solvers `CalcVClock()` / `CalcVClock2Stage()`, mode calculator `NVCalcStateExt()`, programming paths `NVLoadStateExt()`, `NVUnloadStateExt()`, `NVSetStartAddress()`.
- Dependencies: `struct nvidia_par`, `RIVA_HW_STATE`, MMIO access macros from `nv_local.h`, PCI config access for nForce cases, and architecture/chipset classification from `par->Architecture`/`par->Chipset`.
- Integration role: `nvidia.c` uses `NVCalcStateExt()` while composing a mode and `NVLoadStateExt()` / `NVUnloadStateExt()` during save-restore and modeset. This file is the central chipset-generation abstraction layer beneath the fb driver.
- Risks: very large body of chipset-specific magic constants and branchy initialization; arbitration math is heuristic and hard to validate; lots of register programming depends on exact architecture IDs; mistakes here would cause hangs or no display, not clean errors.
- Study notes: split reading into three layers: clock/arbitration helpers, state construction (`NVCalcStateExt()`), then state load/unload (`NVLoadStateExt()`); PRAMIN/PGRAPH setup differs sharply between `< NV_ARCH_10`, `NV_ARCH_10..30`, and `>= NV_ARCH_40`.

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_i2c.c`
- Purpose: software-bitbanged I2C/DDC support for NVIDIA outputs, mainly for EDID retrieval.
- Important symbols: GPIO line handlers `nvidia_gpio_setscl/setsda/getscl/getsda`, bus registration `nvidia_setup_i2c_bus()`, exported lifecycle `nvidia_create_i2c_busses()` / `nvidia_delete_i2c_busses()`, EDID path `nvidia_probe_i2c_connector()`.
- Dependencies: `i2c-algo-bit`, NVIDIA CRTC register helpers `NVReadCrtc`/`NVWriteCrtc`, fb EDID helpers `fb_ddc_read()` and `fb_firmware_edid()`, per-channel storage `struct nvidia_i2c_chan`.
- Integration role: `NVCommonSetup()` creates three logical buses and uses connectors 1/2 for monitor detection; firmware EDID is used as a fallback for connector 1.
- Risks: hard-coded DDC register bases and optional `reverse_i2c` swapping are board-specific heuristics; bus registration failure just nulls `chan->par`; EDID probing is best-effort and can silently fall back to OF or hardware heuristics elsewhere.
- Study notes: connector numbering is 1-based externally but array-backed internally; bus `#2` uses base `0x50` and no class, suggesting a nonstandard path worth checking if debugging detection issues.

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_local.h`
- Purpose: local hardware access and DMA submission macro layer for the NVIDIA fb driver.
- Important symbols: raw MMIO macros `NV_WR08/16/32`, `NV_RD08/16/32`; VGA MMIO helpers `VGA_WR08`, `VGA_RD08`; DMA helpers `NVDmaNext`, `NVDmaStart`, `WRITE_PUT`, `READ_GET`; endian-sensitive `reverse_order()`.
- Dependencies: assumes memory-mapped I/O access, `struct nvidia_par` DMA ring fields, and little-endian bit reversal support from `<linux/bitrev.h>`.
- Integration role: shared substrate for `nv_setup.c`, `nv_hw.c`, `nv_accel.c`, and `nvidia.c`; centralizes the push-buffer protocol and I/O ordering/fencing.
- Risks: macros have side effects and weak type safety; `WRITE_PUT` includes architecture-specific fence behavior (`outb` on i386, `mb()` elsewhere); endian handling is explicit and easy to miss when tracing mono image expansion or cursor upload.
- Study notes: understanding `NVDmaStart`/`WRITE_PUT` is essential for accel analysis; `reverse_order()` explains why some monochrome bitstreams are transformed before upload.

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_of.c`
- Purpose: Open Firmware EDID retrieval fallback for NVIDIA outputs.
- Important symbols: `nvidia_probe_of_connector()`, property name search list `propnames[]`, head-selection logic for `par->twoHeads`.
- Dependencies: OF node traversal (`pci_device_to_OF_node`, `for_each_child_of_node`, `of_get_property`), `EDID_LENGTH`, `kmemdup`, and `struct nvidia_par`.
- Integration role: called after I2C probing fails in `NVCommonSetup()`. It allows display detection on OF-based systems without working DDC access.
- Risks: connector selection relies on child node names ending in `A`/`B`; only fixed-size `EDID_LENGTH` copies are made; return values are coarse `0/-1`.
- Study notes: this file is intentionally narrow; it only supplies raw EDID bytes and leaves parsing/policy to `NVCommonSetup()`.

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_proto.h`
- Purpose: cross-file interface contract for the NVIDIA fb driver.
- Important symbols: setup/register access prototypes, hardware-state APIs, I2C and OF probe APIs, accel exports, and compile-time backlight/I2C stubs.
- Dependencies: ties together `nv_setup.c`, `nv_hw.c`, `nv_accel.c`, `nv_i2c.c`, `nv_of.c`, and optional `nv_backlight.c`.
- Integration role: reveals subsystem ownership and config-conditional API surface; callers can use helper names without caring whether optional features compile in.
- Risks: comments mention `nvidia-i2c.c` and `nv_backlight.h` while actual filenames differ slightly; stubbed-out features change runtime capability silently when configs are off.
- Study notes: good index file for navigating the NVIDIA subtree; especially useful before reading `nvidia.c`.

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_setup.c`
- Purpose: NVIDIA common setup and detection layer, including VGA accessor wrappers, analog-connection sensing, head selection, VRAM/clock capability discovery, EDID-based monitor detection, and flat-panel/CRTC policy.
- Important symbols: register wrappers `NVWrite*/NVRead*`; connector probe helper `NVIsConnected()`; head switcher `NVSelectHeadRegisters()`; config loaders `nv4GetConfig()`, `nv10GetConfig()`; master setup `NVCommonSetup()`.
- Dependencies: `nv_local.h`, `nv_type.h`, `nv_proto.h`, fb EDID helpers, I2C/OF probe helpers, PCI config access, architecture/chipset flags.
- Integration role: `nvidiafb_probe()` calls `NVCommonSetup()` before mapping framebuffer memory. It populates `struct nvidia_par` with register block pointers, RAM size, crystal clocks, panel traits, chosen CRTC, and monitor specs.
- Risks: output detection is heavily heuristic and chipset-specific; multiple fallbacks can override each other; OF/I2C/analog-sense results are merged with module-force parameters; memory sizing and crystal selection differ across generations and special nForce cases.
- Study notes: this is the best file for understanding how `nvidiafb` decides “CRT vs DFP vs TV” and “which head/CRTC”; pay attention to `FlatPanel == -1` and `CRTCnumber == -1` as “autodetect” sentinels.

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_type.h`
- Purpose: core type and bitfield definition header for the NVIDIA driver.
- Important symbols: architecture constants `NV_ARCH_*`; bitfield helper macros `BITMASK`, `SetBF`, `GetBF`, `SetBitField`; register counts `NUM_*_REGS`; structs `nvidia_i2c_chan`, `RIVA_HW_STATE`, `riva_regs`, and the main per-device state `struct nvidia_par`.
- Dependencies: fbdev types, I2C types, VGA state, and all driver translation units.
- Integration role: defines the driver’s in-memory ABI. `nvidia_par` is the shared state hub covering saved modes, MMIO block pointers, display policy, DMA ring bookkeeping, I2C buses, and cursor/backlight-related data.
- Risks: bitfield macros use unusual token tricks and assume expressions like `4:0`; wrong usage would be fragile; `pseudo_palette[16]` in `struct nvidia_par` matches directcolor needs, whereas some other drivers size differently.
- Study notes: read `RIVA_HW_STATE` and `nvidia_par` before tracing mode programming; most cross-file data flow becomes clear once these layouts are known.

## `sources/bpf-next/drivers/video/fbdev/nvidia/nvidia.c`
- Purpose: top-level `nvidiafb` PCI fbdev driver. It owns probing, parameter parsing, mode validation/programming, palette updates, cursor handling, panning, blanking, suspend/resume, framebuffer registration, and wiring in optional accel/backlight.
- Important symbols/config: module params `flatpanel`, `fpdither`, `forceCRTC`, `hwcur`, `noaccel`, `noscale`, `paneltweak`, `vram`, `bpp`, `reverse_i2c`, `nomtrr`, `backlight`, `mode_option`; lifecycle `nvidiafb_probe()`, `nvidia_set_fbinfo()`, `nvidiafb_set_par()`, `nvidiafb_remove()`; mode helpers `nvidia_calc_regs()`, `nvidia_init_vga()`, `nvidia_save_vga()`, `nvidia_write_regs()`.
- Dependencies: everything under `nvidia/`, PCI, fbdev helpers, VGA save/restore, optional PowerMac boot text update, optional backlight/I2C support, write-combining via `arch_phys_wc_add`.
- Integration role: central orchestrator. It detects architecture, allocates/mappings resources, calls `NVCommonSetup()`, exposes `fb_ops`, and switches between software and hardware acceleration based on `var.accel_flags`.
- Risks: raw MMIO and VGA programming with many chipset heuristics; some resource unwinding paths collapse to `-ENODEV` regardless of root cause; VRAM is capped and partitioned manually into usable FB, scratch, cursor, and DMA space; hardware cursor/color-map handling depends on current mode and palette layout.
- Study notes: the main execution chain is `probe -> NVCommonSetup -> nvidia_set_fbinfo -> register_framebuffer`, then `fb_set_par` drives actual hardware programming. The file also shows how fbdev-era drivers mix mode-setting, cursor, PM, and acceleration policy in one module.

## `sources/bpf-next/drivers/video/fbdev/ocfb.c`
- Purpose: platform fbdev driver for the OpenCores VGA/LCD 2.0 controller, using a DMA-coherent framebuffer and direct register programming.
- Important symbols/config: register offsets `OCFB_*`, control bits `OCFB_CTRL_*`, `struct ocfb_dev`; setup path `ocfb_setupfb()`, format init `ocfb_init_var()` / `ocfb_init_fix()`, palette handler `ocfb_setcolreg()`, platform probe/remove, OF match `"opencores,ocfb"`, boot/module `mode_option`.
- Dependencies: platform device/OF resource mapping, DMA coherent allocation, fb mode lookup via `fb_find_mode()`, endian-aware MMIO access via `ioread32/ioread32be`.
- Integration role: a straightforward SoC framebuffer: allocate RAM, program timing registers from `fb_var_screeninfo`, register fb device, and expose only basic I/O plus colormap ops.
- Risks: no `fb_check_var` path is visible, so mode safety depends largely on `fb_find_mode()` and initial format setup; endian detection writes/readbacks `OCFB_VBARA`; probe allocates framebuffer size strictly from visible resolution with no virtual panning room.
- Study notes: `ocfb_setupfb()` is the whole hardware programming story; `little_endian` reflects bus/register endianness, not framebuffer pixel layout; pseudocolor is only enabled for non-grayscale 8bpp.

## `sources/bpf-next/drivers/video/fbdev/offb.c`
- Purpose: generic Open Firmware framebuffer wrapper for already-initialized display hardware. It does not modeset the GPU; it maps firmware-provided framebuffer memory and optionally applies palette “hacks” for several chip families.
- Important symbols: `struct offb_par`; palette types enum `cmap_*`; fb ops `offb_setcolreg`, `offb_blank`, `offb_set_par`, `offb_destroy`; resource/map helpers `offb_map_reg()`, `offb_init_palette_hacks()`, `offb_init_fb()`, `offb_init_nodriver()`; two platform drivers `bootx-noscreen` and `of-display`.
- Dependencies: OF properties (`width`, `height`, `depth`, `linebytes`, `address`, `linux,bootx-*`), aperture management, platform device plumbing, optional PPC32/BootX pieces, assorted MMIO palette programming paths for ATI/IBM/QEMU devices.
- Integration role: fallback/simple display bring-up based on firmware state, especially on PowerPC/Open Firmware systems. It translates OF node properties into a registered fbdev and keeps enough palette control to blank/unblank or support 8bpp updates.
- Risks: address discovery is explicitly heuristic and platform-specific; supported depths are limited to 8/15/16/32; palette handling varies by chipset and may be unavailable (`cmap_unknown` -> static pseudocolor); offb assumes firmware left hardware usable.
- Study notes: the most important conceptual split is “map and expose existing framebuffer” versus “real GPU driver”; `offb_init_palette_hacks()` shows how much device-specific knowledge is needed even for a supposedly generic OF framebuffer.

## `sources/bpf-next/drivers/video/fbdev/omap/Kconfig`
- Purpose: Kconfig surface for the legacy OMAP1 framebuffer stack and optional LCD-controller features.
- Important symbols/config: `FB_OMAP` main tristate; `FB_OMAP_LCDC_EXTERNAL`; `FB_OMAP_LCDC_HWA742`; `FB_OMAP_MANUAL_UPDATE`; `FB_OMAP_LCD_MIPID`; `FB_OMAP_DMA_TUNE`.
- Dependencies: `FB_OMAP` depends on `FB` and `ARCH_OMAP1 || (ARM && COMPILE_TEST)` and selects `FB_IOMEM_HELPERS`; some options additionally depend on `SPI_MASTER` or the external LCD-controller option.
- Integration role: compile-time feature gates for the OMAP fb implementation and associated external-panel/controller helpers referenced by the local Makefile.
- Risks: `FB_OMAP_LCDC_EXTERNAL` and manual-update options imply materially different runtime behavior for display refresh, but the implementation files are not shown here; `CONFIG_FB_OMAP` being built-in matters because `lcd_dma.o` is forced `obj-y`.
- Study notes: read together with the Makefile to understand which source files become part of the driver under each configuration combination.

## `sources/bpf-next/drivers/video/fbdev/omap/Makefile`
- Purpose: Kbuild wiring for the OMAP1 framebuffer subsystem.
- Important symbols/config: `obj-$(CONFIG_FB_OMAP) += omapfb.o`; unconditional built-in helper under enabled config `obj-y += lcd_dma.o`; core object list `omapfb_main.o lcdc.o`; optional external controller `sossi.o`, `hwa742.o`; board/panel objects `lcd_ams_delta.o`, `lcd_palmte.o`, `lcd_mipid.o`.
- Dependencies: Kconfig symbols decide inclusion; the comment “must be built-in” for `lcd_dma.o` is operationally important.
- Integration role: shows the OMAP driver is split into main driver, LCD controller, DMA support, optional external bus/controller support, and board/panel-specific LCD glue.
- Risks: mixed use of `obj-y` and compound `*-yy`/`*-y$(CONFIG...)` patterns makes built-in behavior non-obvious; `lcd_dma.o` being forced built-in means module/built-in combinations need attention when reasoning about link composition.
- Study notes: `omapfb-objs := $(objs-yy)` means the `omapfb.o` composite contains only the `objs-yy` set, while panel objects are added separately via `obj-$(CONFIG_FB_OMAP) += $(lcds-yy)`.
