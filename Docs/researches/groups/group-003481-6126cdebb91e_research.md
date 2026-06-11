## `sources/bpf-next/drivers/video/fbdev/au1200fb.c`
- AU1200 fbdev/LCD controller driver: owns panel/window presets, allocates one `fb_info` per LCD plane, programs controller MMIO through global `lcd`, and exposes standard fb ops plus a private ioctl ABI (`AU1200_LCD_FB_IOCTL`) for screen/window/panel control.
- Important symbols: `struct au1200fb_device`; static `windows[]` and `known_lcd_panels[]`; `winbpp()`, `au1200_setlocation()`, `au1200_setpanel()`, `au1200_setmode()`; custom ioctl helpers `set_global/get_global/set_window/get_window`; probe path `au1200fb_drv_probe()` and PM hooks. It depends on `au1200fb.h` register macros, `asm/mach-au1x00/au1200fb.h` platform data callbacks, clk API, DMA-coherent fb memory, and fbdev core.
- Risks/study notes: driver state is mostly global (`lcd`, `panel`, `win`, `_au1200fb_infos[]`) with no visible locking, so ioctl/blank/suspend/probe paths can race; `au1200fb_fb_check_var()` uses `win->w[0].mode_winctrl1` when filling bitfields even for other planes; `set_window()` programs scale bits from `xsize/ysize` rather than `xscale/yscale`; unknown ioctls fall through with success instead of `-ENOTTY`; several comments mark incomplete behavior (off-screen handling, cursor, mono/STN support).

## `sources/bpf-next/drivers/video/fbdev/au1200fb.h`
- Hardware definition header for the AU1200 LCD controller: MMIO register layout (`struct au1200_lcd`) plus bitfield/mask macros for screen timing, window control, PWM, interrupts, cursor, FIFO, and output mask.
- Integration is direct and low-level: `au1200fb.c` casts the fixed controller base `AU1200_LCD_ADDR` to this struct and writes fields directly with `wmb()` barriers; typedef-style aliases `uint8`/`uint32` are local ABI conveniences.
- Risks/study notes: this header hard-codes the controller base and relies on `volatile` struct accesses rather than accessor helpers; several FIFO interrupt flag macros share the same bit position, which looks copy/paste-prone and merits cross-checking against hardware docs.

## `sources/bpf-next/drivers/video/fbdev/broadsheetfb.c`
- Architecture-independent fbdev driver for the E-Ink Broadsheet controller: abstracts transport through board callbacks, initializes panel timing from `panel_table[]`, pushes framebuffer contents to the controller, and can rewrite waveform firmware into controller SPI flash via a sysfs attribute.
- Key pieces: transport split between GPIO and MMIO helpers (`broadsheet_send_command`, `broadsheet_write_reg`, burst writers); firmware/SPIFLASH path (`broadsheet_store_waveform_to_spiflash`, `broadsheet_loadstore_waveform`); deferred-IO update path (`broadsheetfb_dpy_deferred_io`, `broadsheetfb_dpy_update_pages`, `broadsheetfb_dpy_update`). Dependencies are `video/broadsheetfb.h`, board-supplied ops in `struct broadsheet_board`, firmware loading, vmalloc framebuffer storage, and fb deferred I/O.
- Risks/study notes: `broadsheet_spiflash_rewrite_sector()` appears to mix absolute flash addresses with sector-relative buffer offsets/lengths, which is a likely correctness bug; waveform storage is serialized with `io_lock`, but display init/update code is heavily command-sequence dependent and timing-sensitive; the damage callbacks trigger full display updates, so write amplification may be high.

## `sources/bpf-next/drivers/video/fbdev/bt431.h`
- Inline helper header for the Bt431 cursor generator used by DECstation-class hardware: defines the 32-bit-aligned register block, indirect register numbers, cursor RAM range, command bits, and cursor programming helpers.
- Important helpers: `bt431_select_reg()`, autoincremented reg/cursor-RAM accessors, `bt431_enable_cursor()`, `bt431_position_cursor()`, `bt431_set_cursor()`, `bt431_init_cursor()`. Integration relies on callers mapping `struct bt431_regs` and supplying mask/data plus `ROP_XOR` semantics.
- Risks/study notes: helpers assume specific bus write semantics and use barriers to avoid compiler byte-splitting; `bt431_position_cursor()` contains hard-coded timing “magic” offsets from old MACH sources, so portability depends on matching display timing assumptions.

## `sources/bpf-next/drivers/video/fbdev/bt455.h`
- Inline helper header for the Bt455 grayscale/overlay DAC: defines the byte-wide, 32-bit-aligned register layout and tiny accessor helpers for color map and overlay writes.
- Important symbols: `struct bt455_regs`, `bt455_select_reg()`, `bt455_reset_reg()`, `bt455_read_cmap_next()`, `bt455_write_cmap_next()`, and overlay helpers. Integration is intended for monochrome/overlay fb drivers that need precise register sequencing.
- Risks/study notes: access protocol depends on dummy reads/writes and exact ordering with memory barriers; there are no bounds checks in the helpers, so callers must validate register indices and expected DAC state.

## `sources/bpf-next/drivers/video/fbdev/bw2.c`
- OpenFirmware/SBus fbdev driver for the monochrome Sun BWTWO adapter: maps control registers and framebuffer RAM, derives default timing from hardware status when OF properties are absent, and exposes standard sbusfb mmap/ioctl helpers plus software blanking.
- Key pieces: `bw2_blank()`, `bw2_do_default_mode()` with monitor-specific register scripts, `bw2_probe()`/`bw2_remove()`, `bw2_sbusfb_mmap()` and `bw2_sbusfb_ioctl()`. Dependencies are OF resource mapping, `sbuslib.h`, and Sun fb ioctl helpers.
- Risks/study notes: mode programming is table-driven and tied to legacy monitor IDs; if OF already provides geometry the driver skips that path; functionality is intentionally minimal, with no acceleration and only video enable/disable blanking.

## `sources/bpf-next/drivers/video/fbdev/c2p.h`
- Small export header for chunky-to-planar conversion helpers used by planar framebuffer code.
- Declares `c2p_planar()` for one-plane-per-word layouts and `c2p_iplan2()` for 2-byte interleaved planar layouts; both operate on 8-bit chunky source pixels and are implemented in companion `.c` files.
- Study note: this is a pure interface header; validation of `bpp`, alignment, and endianness assumptions is deferred to the implementations.

## `sources/bpf-next/drivers/video/fbdev/c2p_core.h`
- Core bit-manipulation primitives for fast C2P conversion: pairwise transpose step `_transp()`, mask generator `get_mask()`, 4-word/8-word transpose routines, and `comp()` for masked word composition.
- Integration role: this is the shared algorithmic kernel used by both `c2p_iplan2.c` and `c2p_planar.c`; the comment explicitly says it assumes big-endian execution.
- Risks/study notes: correctness depends on fixed transpose schedules and endianness; invalid `n`/`m` cases hit `BUILD_BUG()`, so callers are expected to pass only known compile-time-supported values.

## `sources/bpf-next/drivers/video/fbdev/c2p_iplan2.c`
- Implements C2P conversion from 8-bit chunky pixels into interleaved planar framebuffers with 2-byte interleave, exporting `c2p_iplan2()`.
- Important symbols: `c2p_16x8()` transpose pipeline, `perm_c2p_16x8[]`, `store_iplan2()` / `_masked()`, and the main line/block walker in `c2p_iplan2()`. It depends on `c2p_core.h`, unaligned big-endian helpers, and assumes `bpp` is 2/4/8.
- Risks/study notes: there is no runtime validation of `bpp`; storage is explicitly big-endian; the single-word path computes `last` from `((dst_idx + width) % 16)`, so exact 16-pixel coverage deserves scrutiny because the resulting mask can become zero.

## `sources/bpf-next/drivers/video/fbdev/c2p_planar.c`
- Implements C2P conversion from 8-bit chunky pixels into classic planar framebuffers with separate planes, exporting `c2p_planar()`.
- Key pieces: `c2p_32x8()` transpose schedule, `perm_c2p_32x8[]`, `store_planar()` / `_masked()`, and the width-sliced main loop that handles leading, full, and trailing 32-pixel chunks. It depends on the same core transpose helpers and big-endian word stores.
- Risks/study notes: `bpp` is assumed to be 1..8 with no guard; exact-block single-word updates should be checked for the same mask-edge-case pattern as `c2p_iplan2()`; performance and correctness both rely on the documented big-endian assumption.

## `sources/bpf-next/drivers/video/fbdev/carminefb.c`
- PCI fbdev driver for the Fujitsu Carmine GPU, supporting up to two displays with fixed 32-bit truecolor framebuffers and a tiny built-in mode database (`640x480`, `800x600`).
- Important symbols/config: module params `fb_mode`, `fb_mode_str`, `fb_displays`; hardware wrappers `c_set_disp_reg()` / `c_set_hw_reg()`; mode validation `carmine_check_var()`; display programming `carmine_init_display_param()` and `set_display_parameters()`; global hardware bring-up `init_hardware()`; per-display allocation in `alloc_carmine_fb()`. It depends on `carminefb.h`, `carminefb_regs.h`, PCI BAR mapping, and fbdev core.
- Risks/study notes: mode support is hard-coded and per-driver, not EDID/firmware driven; DRAM init values are compile-time board assumptions; the mutable global `carminefb_fix` is reused across probe/remove; there is no PM support and no per-display mode independence beyond the shared module parameter.

## `sources/bpf-next/drivers/video/fbdev/carminefb.h`
- Configuration header for Carmine: BAR indices, display-memory sizing, display-selection bits, and compile-time DRAM initialization constants for two board configurations.
- Integration role: `carminefb.c` consumes these macros directly during probe and DRAM bring-up; `CARMINE_DISPLAY_MEM` and `CARMINE_TOTAL_DISPLAY_MEM` define the memory window the driver maps and slices per display.
- Risks/study notes: the file assumes one of the config blocks is selected by Kconfig; the guard names are inconsistent (`CONFIG_FB_CARMINE_DRAM_EVAL` vs `CONFIG_CARMINE_DRAM_CUSTOM`), which is worth verifying; display memory is sized around the largest supported built-in mode only.

## `sources/bpf-next/drivers/video/fbdev/carminefb_regs.h`
- Raw register map/bitfield header for the Carmine GPU: block base offsets, display-layer register offsets, control-register offsets, and bit encodings for display, cursor, DRAM controller, and graph engine setup.
- Integration is direct: `carminefb.c` uses these offsets in simple `readl/writel` wrappers without additional abstraction.
- Study note: this header is effectively the hardware ABI for the driver; names are broad and largely undocumented here, so pairing it with the programming sequences in `carminefb.c` is the main way to understand intended usage.

## `sources/bpf-next/drivers/video/fbdev/cg14.c`
- SBus/OpenFirmware fbdev driver for Sun CG14 (“cgfourteen”): maps control blocks, CLUT, cursor, and framebuffer RAM; exposes sbusfb mmap/ioctl helpers; supports palette writes and MDI pixel-mode ioctls.
- Key symbols: `struct cg14_par`, reset helper `__cg14_reset()`, `cg14_setcolreg()`, `cg14_pan_display()`, `cg14_sbusfb_ioctl()` handling `MDI_RESET`, `MDI_GET_CFGINFO`, and `MDI_SET_PIXELMODE`, plus the large `__cg14_mmap_map` describing alternate memory views. Dependencies are OF mapping, `sbuslib.h`, and Sun MDI ioctl ABI.
- Risks/study notes: fbdev state stays 8-bit pseudocolor even though ioctls can switch hardware pixel mode to 16/32-bit, so userspace/kernel state can diverge; panning is only used as a graphics-mode escape hatch and rejects real offsets; CLUT writes ignore transparency despite comments describing ARGB entries.

## `sources/bpf-next/drivers/video/fbdev/cg3.c`
- SBus/OpenFirmware fbdev driver for Sun CG3/cgRDI hardware: programs legacy timing registers when firmware does not provide geometry, manages the Brooktree DAC palette, and supports blanking plus mmap/ioctl via sbus helpers.
- Important pieces: `cg3_setcolreg()` with the packed software shadow colormap `sw_cmap`, `cg3_blank()`, `cg3_rdi_maybe_fixup_var()` parsing OF `params`, default mode tables `cg3regvals_*`, and `cg3_do_default_mode()`. Dependencies are OF, SBus mappings, and Brooktree-style DAC register access.
- Risks/study notes: palette loading logic is intentionally unusual because hardware consumes 4-color chunks; RDI geometry parsing is string-based and fragile; acceleration is absent and default-mode programming is tightly bound to legacy monitor IDs.

## `sources/bpf-next/drivers/video/fbdev/cg6.c`
- SBus/OpenFirmware fbdev driver for Sun CG6/GX/TGX hardware with hardware acceleration for fill/copy/mono image blit in addition to standard palette, blanking, mmap, and ioctl support.
- Key symbols: register-block structs for FBC/THC/TEC/Brooktree; `cg6_sync()` polling engine idle; accelerated ops `cg6_fillrect()`, `cg6_copyarea()`, `cg6_imageblit()`; initialization helpers `cg6_bt_init()` and `cg6_chip_init()`; mmap table `cg6_mmap_map[]`. It depends on `sbuslib.h`, OF mappings, and direct command programming of the frame buffer controller.
- Risks/study notes: synchronization is polling-based and `cg6_sync()` always returns success even if the loop expires; accelerated paths assume 8-bit pseudocolor hardware mode; `cg6_pan_display()` is not real panning and only resets graphics state/hides the cursor.

## `sources/bpf-next/drivers/video/fbdev/chipsfb.c`
- PCI fbdev driver for the Chips & Technologies 65550, using fixed VGA/extended-register I/O port programming rather than MMIO register blocks; it exposes a single 800x600 framebuffer in 8bpp or 15-bit/16bpp mode.
- Important symbols/config: port-access macros (`write_xr`, `write_fr`, `write_cr`, etc.); `chipsfb_check_var()` forcing 800x600 and 8/16bpp; `chipsfb_set_par()` selecting palette vs 555 truecolor programming; static register init tables and `chips_hw_init()`; PCI probe `chipsfb_pci_init()` with PowerMac backlight handling. Dependencies are PCI BAR0 framebuffer mapping, legacy VGA I/O space, and optional `CONFIG_PMAC_BACKLIGHT`.
- Risks/study notes: the file explicitly supports only one chip because it drives fixed I/O ports globally; `chipsfb_fix.smem_len` is hard-coded to 1 MiB despite comments describing 2 MiB variants; remove path omits `fb_dealloc_cmap()`, `framebuffer_release()`, and `pci_disable_device()`, so teardown is incomplete; suspend/resume only blanks/unblanks and does not visibly re-run hardware init.
