## `sources/bpf-next/drivers/video/fbdev/ps3fb.c`
- Purpose: PS3 framebuffer driver layered over PS3 hypervisor GPU calls. It manages XDR-backed system-visible framebuffer memory, copies/blits into GPU DDR framebuffer memory, and flips on vblank.
- Important symbols/config:
  - `ps3fb_priv` is the global singleton state: LV1 context/memory handles, mapped `gpu_driver_info`, vblank waitqueue, flip/open counters, blank/kthread state.
  - `ps3fb_par` stores per-fb mode/framebuffer layout: DDR/XDR line sizes, frame sizes, offsets, number of frames.
  - `ps3fb_modedb[]` encodes PS3AV broadcast/full/VESA modes; `FIRST_NATIVE_MODE_INDEX` splits reduced vs full-resolution entries.
  - `ps3fb_find_mode()`, `ps3fb_check_var()`, `ps3fb_set_par()` are the mode-validation/programming core.
  - IOCTLs include generic `FBIOGET_VBLANK`/`FBIO_WAITFORVSYNC` and PS3-specific `PS3FB_IOCTL_*`.
- Dependencies/integration:
  - Depends heavily on PS3 arch APIs: `lv1_gpu_*`, `ps3av_*`, `ps3_system_bus_*`, PS3 IRQ plumbing, and global `ps3fb_videomemory`.
  - Registers as `ps3_system_bus_driver`; exposes a normal `fb_info` plus PS3-specific control path for userland flipping.
  - Uses a helper kthread plus vsync IRQ handler to keep single-buffer console updates synchronized when external flipping is disabled.
- Risks:
  - Global singleton state and global atomics make multi-device assumptions impossible.
  - `ps3fb_wait_for_vsync(u32 crtc)` ignores `crtc`; interrupt handling is effectively tied to head B (`display_head[1]`, `VSYNC_1`).
  - Mode selection and framebuffer offset math are delicate; `full_offset`/`fb_offset`/`pan_offset` correctness is central to visible output.
  - Shutdown/error paths mix many LV1 resources; ordering bugs would be hard to diagnose.
- Study notes:
  - Read `ps3fb_sync_image()` and `ps3fb_sync()` first: they explain the driver’s real data path.
  - Then trace `probe -> fb_find_mode/check_var/set_par -> irq/kthread -> ioctl`.
  - The distinction between XDR “screen buffer” and DDR display memory is the key architectural idea.

## `sources/bpf-next/drivers/video/fbdev/pvr2fb.c`
- Purpose: Dreamcast/PCI PowerVR2 framebuffer driver with mode programming via direct MMIO, optional DMA-backed writes, and board-specific init for Dreamcast vs PCI cards.
- Important symbols/config:
  - Global `currentpar` tracks live timing/register state; `fb_info` is also global.
  - `pvr2_modedb[]` is tiny: NTSC interlaced, a broken NTSC 240-line mode, and VGA 640x480.
  - `pvr2fb_set_par()` derives hardware border/display-window values from fb timings and cable/output mode.
  - `pvr2_init_display()` writes the actual display registers; `pvr2_update_display()` updates scanout start addresses for panning.
  - Optional features: `CONFIG_PVR2_DMA`, `CONFIG_SH_STORE_QUEUES`, `CONFIG_SH_DREAMCAST`, `CONFIG_PCI`.
- Dependencies/integration:
  - Uses Dreamcast-specific registers (`PCTRA`, `PDTRA`, `VOUTC`) and optionally SH DMA/store queues.
  - Board dispatch is via `board_driver[]`, calling either Dreamcast init or PCI probe/driver registration.
  - Exposes standard fbdev ops; deferred mode/pan/blank changes are applied in the vertical blank IRQ handler.
- Risks:
  - Heavily global design (`currentpar`, `fb_info`, deferred state flags) limits reentrancy and multi-device safety.
  - `pvr2fb_set_par()` computes `disp_start` as `smem_start + (line_length * yoffset) * line_length`; this arithmetic is unusual and worth scrutiny because it multiplies by `line_length` twice.
  - Comments explicitly say some timing constants and modes are under-researched/broken.
  - Deferred state (`do_vmode_full`, `do_vmode_pan`, `do_blank`) is shared mutable state touched by IRQ and normal paths.
- Study notes:
  - The large file comment explains the pseudo-margin conversion model; that is the conceptual center.
  - Compare `pvr2fb_check_var()` and `pvr2fb_set_par()` to see how fb timings map back to Dreamcast registers.
  - For platform split, read `pvr2fb_common_init()`, then Dreamcast init, then PCI probe.

## `sources/bpf-next/drivers/video/fbdev/pxa168fb.c`
- Purpose: Framebuffer driver for the Marvell PXA168/910 LCD controller, programming “dumb panel” timing/output registers and graphics DMA.
- Important symbols/config:
  - Pixel-format normalization is split between `determine_best_pix_fmt()`, `set_pix_fmt()`, and `fbi->pix_fmt`.
  - `pxa168fb_check_var()` validates geometry, total timing <= 2048, and framebuffer size.
  - `set_clock_divider()` converts fb `pixclock` into controller divider programming at `LCD_CFG_SCLK_DIV`.
  - `set_dma_control0()/1()`, `set_graphics_start()`, `set_dumb_panel_control()`, and `set_dumb_screen_dimensions()` are the main register writers.
  - `pxa168fb_probe()` allocates WC DMA framebuffer memory, maps registers, applies platform-provided mode/pixel format, enables clock/IRQ, and registers fbdev.
- Dependencies/integration:
  - Depends on platform data `struct pxa168fb_mach_info` from `<video/pxa168fb.h>` plus local register/macro header `pxa168fb.h`.
  - Uses platform resources, `LCDCLK`, WC DMA memory, shared IRQ, and modelist generation from platform modes.
  - Registers as a `platform_driver` named `"pxa168-fb"`.
- Risks:
  - `pxa168fb_check_var()` writes `fbi->pix_fmt` as a side effect during validation; callers assume this remains consistent with the later applied `var`.
  - `clk_prepare_enable(fbi->clk)` return value is ignored.
  - IRQ handler only clears `GRA_FRAME_IRQ0`; other interrupt causes are ignored.
  - `set_mode()` with `ystretch` can make `yres_virtual` fill all framebuffer memory, so panning size depends on allocated `smem_len`.
- Study notes:
  - Read `probe()` first to see lifetime and resource ownership.
  - The effective display programming path is `set_mode()`/`pxa168fb_init_mode()` -> `check_var()` -> `set_par()`.
  - Local header macros are essential; this `.c` is not readable in isolation.

## `sources/bpf-next/drivers/video/fbdev/pxa168fb.h`
- Purpose: Register map and bitfield macros for the PXA168 LCD/SPU block used by `pxa168fb.c`.
- Important symbols/config:
  - Address offsets for DMA/video/graphics start, pitch, active area, porch, blanking, SRAM, clock divider, dumb-panel control, pad control, and IRQ registers.
  - Bitfield helpers such as `CFG_GRA_ENA()`, `CFG_GRAFORMAT()`, `CFG_INV_*()`, `GRA_FRAME_IRQ0_ENA()`.
  - Enumerated hardware pixel/panel modes: `VMODE_*`, `GMODE_*`, `DUMB*`, `IOPAD_*`.
- Dependencies/integration:
  - Consumed directly by `pxa168fb.c`; provides ABI-like hardware constants rather than kernel/user ABI.
  - Many macros mirror exact register layout, so they are part of the hardware programming contract.
- Risks:
  - Macro volume is high; wrong macro selection can silently misprogram unrelated bits.
  - Some names overlap conceptually (`DMAFORMAT` vs `GRAFORMAT`, `VMODE_*` vs `GMODE_*`), so call-site discipline matters.
- Study notes:
  - Group by register families: graphics DMA, timing/porch, dumb-panel control, IRQs.
  - When reading the driver, map each `writel()` target back here to understand field semantics.

## `sources/bpf-next/drivers/video/fbdev/pxa3xx-gcu.c`
- Purpose: Kernel-side command submission driver for the PXA3xx Graphics Controller Unit, intended to pair with DirectFB userspace via `write()`, `ioctl()`, and `mmap()`.
- Important symbols/config:
  - `pxa3xx_gcu_priv` owns MMIO, clock, shared DMA block, miscdevice, waitqueues, spinlock, and linked lists of batch buffers (`free`, `ready`, `running`).
  - `pxa3xx_gcu_shared` is a shared-memory control/statistics block; `SHARED_SIZE` page-aligns it.
  - `pxa3xx_gcu_reset()`, `run_ready()`, `flush_running()`, IRQ handler, and wait helpers implement the batch-ring execution model.
  - User API is very small: `PXA3XX_GCU_IOCTL_RESET`, `PXA3XX_GCU_IOCTL_WAIT_IDLE`, `write()` for batch submission, `mmap()` for shared block or raw MMIO.
- Dependencies/integration:
  - Platform driver with optional DT match `"marvell,pxa300-gcu"`.
  - Uses DMA coherent memory for the shared ring and per-batch command buffers, plus a miscdevice on fixed minor `PXA3XX_GCU_MINOR`.
  - Direct userspace MMIO mapping makes this tightly coupled to a matching userspace driver.
- Risks:
  - Strong ABI coupling: `struct pxa3xx_gcu_shared`, ioctl numbers, and mmap layout must match userspace exactly.
  - Exposes controller MMIO directly to userspace through `mmap()`, which is powerful but fragile.
  - `pxa3xx_gcu_free_buffers()` frees only the `free` list; correctness depends on `remove()` first waiting idle so no buffers remain in `ready`/`running`.
  - Timeouts in `wait_idle`/`wait_free` are heuristic and infer hangs from unchanged register state.
- Study notes:
  - The queue model is simpler than it looks: userspace writes one batch, kernel appends end marker, queues DMA address, hardware consumes indirect buffers.
  - Read `write()` + `run_ready()` + IRQ handler together.
  - Debug macros (`QPRINT`, `QDUMP`, `QERROR`) encode the ring-buffer execution state well.

## `sources/bpf-next/drivers/video/fbdev/pxa3xx-gcu.h`
- Purpose: Shared userspace/kernel ABI header for the PXA3xx GCU miscdevice.
- Important symbols/config:
  - `PXA3XX_GCU_BUFFER_WORDS`, `PXA3XX_GCU_BATCH_WORDS`, `PXA3XX_GCU_SHARED_MAGIC`.
  - `struct pxa3xx_gcu_shared` contains the ring buffer, `hw_running`, physical address, counters/statistics, and ABI magic.
  - IOCTL definitions: `PXA3XX_GCU_IOCTL_RESET`, `PXA3XX_GCU_IOCTL_WAIT_IDLE`.
- Dependencies/integration:
  - Included by `pxa3xx-gcu.c`; intended to be shared with userspace counterpart.
  - `PXA3XX_GCU_SHARED_MAGIC` is the explicit ABI version guard.
- Risks:
  - Layout stability matters; changing struct fields or magic breaks existing userspace.
  - Uses native C types like `bool` and `unsigned long`, so ABI shape depends on architecture/compiler assumptions.
- Study notes:
  - Treat this as ABI, not just internal declarations.
  - `buffer_phys` inside the shared struct explains why reset seeds the shared block before hardware start.

## `sources/bpf-next/drivers/video/fbdev/pxa3xx-regs.h`
- Purpose: Register and bitfield definitions for the PXA LCD controller family, used heavily by `pxafb.c`.
- Important symbols/config:
  - Core control/status registers: `LCCR0..5`, `LCSR`, `LCSR1`, `LIIDR`, frame-branch registers, overlay registers, smart-panel registers.
  - Helper macros for packing timing fields: `LCCR1_*`, `LCCR2_*`, `LCCR3_*`, overlay control macros, palette command bit `LDCMD_PAL`.
  - Status/mask bits for IRQ handling and frame-branch completion.
- Dependencies/integration:
  - This header is the hardware contract behind `pxafb.c` timing setup, palette DMA chaining, smart-panel commands, and overlay control.
- Risks:
  - Packed-field macros assume callers pass already-valid values; many are “minus 1” encodings.
  - Overlay and smart-panel paths share the same register namespace, so mode-specific misuse is easy.
- Study notes:
  - Best read alongside `setup_parallel_timing()`, `setup_frame_dma()`, and overlay enable/disable routines in `pxafb.c`.
  - Distinguish control bits from status bits; names are similar but roles differ.

## `sources/bpf-next/drivers/video/fbdev/pxafb.c`
- Purpose: Main framebuffer driver for PXA2xx/PXA3xx LCD controllers, including base scanout, optional smart-panel refresh, optional overlays, cpufreq handling, DT/platform-data mode setup, and power sequencing.
- Important symbols/config:
  - `pxafb_info` is the central object; shadow register fields `reg_lccr*` hold programmed state.
  - Format/timing pipeline: `pxafb_check_var()` -> `pxafb_set_par()` -> `pxafb_activate_var()`.
  - DMA setup is descriptor-driven via `setup_frame_dma()` and `setup_base_frame()`.
  - Controller state machine: `C_*` enums, `pxafb_schedule_work()`, `set_ctrlr_state()`, worker `pxafb_task()`.
  - Optional subsystems:
    - `CONFIG_FB_PXA_OVERLAY`: overlay framebuffers and branch descriptors.
    - `CONFIG_FB_PXA_SMARTPANEL`: smart-panel command queue and refresh thread.
    - `CONFIG_CPU_FREQ`: disable/reenable around LCD clock changes.
    - `CONFIG_FB_PXA_PARAMETERS`: command-line overrides.
- Dependencies/integration:
  - Depends on `pxafb.h`, `pxa3xx-regs.h`, platform data `video-pxafb.h`, optional DT graph/display timing parsing, regulator, clock, DMA coherent descriptor memory, and allocated framebuffer RAM.
  - Registers as platform driver `"pxa2xx-fb"` with OF matches for PXA270/PXA300/PXA2xx LCDC.
  - Integrates with fbdev core, cpufreq notifiers, PM ops, and optional backlight/LCD platform callbacks.
- Risks:
  - Very stateful driver: shadow registers, async worker, IRQ completions, smart-panel thread, cpufreq transitions, and overlays all interact.
  - Timing and pixel-format encoding are spread across helper layers (`pxafb_var_to_bpp`, `pxafb_var_to_lccr3`, `pxafb_set_pixfmt`); mistakes here propagate into both controller and palette setup.
  - Overlay support uses `var.nonstd` as an encoded transport for xpos/ypos/format, which is opaque and easy to misuse.
  - Memory ownership is mixed: DMA descriptors via coherent DMA, primary framebuffer via `alloc_pages_exact`, overlays via separate allocations.
- Study notes:
  - Start with `pxafb_probe()` and `pxafb_init_fbinfo()` for object construction.
  - Then follow base path: `check_var` -> `set_par` -> `activate_var` -> `set_ctrlr_state`.
  - Only after that read overlay and smart-panel blocks; they are substantial side subsystems.

## `sources/bpf-next/drivers/video/fbdev/pxafb.h`
- Purpose: Internal data structures and constants for `pxafb.c`.
- Important symbols/config:
  - DMA/palette enums: `PAL_*`, `DMA_*`.
  - `struct pxafb_dma_descriptor` and `struct pxafb_dma_buff` define the in-memory descriptor/palette/cmd layout.
  - Overlay encoding helpers: `NONSTD_TO_XPOS`, `NONSTD_TO_YPOS`, `NONSTD_TO_PFOR`; overlay structs and ops.
  - `struct pxafb_info` aggregates fbdev state, DMA resources, register shadows, power hooks, optional smart-panel/overlay/cpufreq pieces.
  - Controller state enum `C_*`, basic resolution limits, `PXA_NAME`.
- Dependencies/integration:
  - Private header for `pxafb.c`; it is the structural map for nearly all runtime state.
  - Encodes internal conventions such as doubled DMA/palette descriptors for branch updates.
- Risks:
  - `struct pxafb_info` is dense and configuration-sensitive; field meaning changes with `#ifdef` blocks.
  - `NONSTD_TO_*` packing of overlay metadata into `var.nonstd` is effectively a private API.
- Study notes:
  - Read this before deep-diving `pxafb.c`; many helper functions make more sense once descriptor layout and state fields are visible.
  - The doubled descriptor arrays explain the branch/pan logic in the main driver.

## `sources/bpf-next/drivers/video/fbdev/q40fb.c`
- Purpose: Minimal framebuffer driver for the Q40 platform using a statically mapped physical screen region.
- Important symbols/config:
  - Fixed screen description in `q40fb_fix` and default mode in `q40fb_var`.
  - `Q40_PHYS_SCREEN_ADDR` is the hard-coded framebuffer physical base.
  - Only custom fb op is `q40fb_setcolreg()`, which fills pseudo-palette entries for truecolor.
- Dependencies/integration:
  - Depends on Q40 platform detection (`MACH_IS_Q40`) and `master_outb(..., DISPLAY_CONTROL_REG)` from Q40 platform headers.
  - Uses a synthetic `platform_device` plus matching `platform_driver`; no DT/resources/IRQ flow.
  - Exposes a simple fbdev instance with `screen_base` pointing directly at the mapped physical address.
- Risks:
  - No remove path; module init registers both driver and device and leaves teardown implicit.
  - Assumes framebuffer memory is already mapped by platform setup.
  - Color layout in `q40fb_var`/`setcolreg()` is unusual and worth double-checking if color correctness matters.
- Study notes:
  - This is a good contrast file: almost no dynamic programming, just static mode + registration.
  - Most of the logic is in probe and palette setup.

## `sources/bpf-next/drivers/video/fbdev/riva/Makefile`
- Purpose: Build wiring for the Riva framebuffer driver objects.
- Important symbols/config:
  - `obj-$(CONFIG_FB_RIVA) += rivafb.o`
  - Composite object list: `fbdev.o`, `riva_hw.o`, `nv_driver.o`
  - Conditional I2C support: `rivafb-i2c.o` added under `CONFIG_FB_RIVA_I2C`
- Dependencies/integration:
  - Kbuild glue only; defines how the Riva fbdev module is assembled from subobjects.
  - `CONFIG_FB_RIVA` and `CONFIG_FB_RIVA_I2C` are the relevant configuration gates visible here.
- Risks:
  - No code logic here; only risk is build composition changing with config.
- Study notes:
  - Useful as an entry point for locating implementation split: fbdev front-end, hardware layer, NV-specific driver, optional I2C/DDC support.
