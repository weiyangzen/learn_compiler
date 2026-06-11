## `sources/bpf-next/drivers/video/fbdev/geode/gx1fb_core.c`
- Top-level fbdev PCI driver for Geode GX1 + CS5530 video; owns mode selection, fb_info setup, BAR/MMIO mapping, module parameters (`mode`, `crt`, `panel`), and framebuffer registration.
- Key flow is `gx1fb_probe()` → `gx1fb_init_fbinfo()` → `gx1fb_map_video_memory()` → `fb_find_mode()` → `gx1fb_check_var()`/`gx1fb_set_par()`; hardware-specific work is delegated through `struct geodefb_par` ops (`gx1_dc_ops`, `cs5530_vid_ops`), and line pitch is quantized by `gx1_line_delta()` to 1K/2K/4K.
- Risks/study notes: error/remove cleanup looks inconsistent with requested PCI regions (`vid_regs` maps BAR0 but some cleanup paths release BAR1); `gx1fb_map_video_memory()` has several early-return leak paths; timing validation is explicitly missing (`FIXME`), so accepted modes are mostly constrained by tables/memory/panel bounds.

## `sources/bpf-next/drivers/video/fbdev/geode/gxfb.h`
- Hardware contract header for Geode GX fbdev: defines `struct gxfb_par`, register counts/state-save buffers, MSR bitfields, and typed accessors for GP/DC/VP/FP register blocks.
- Important symbols are the register enums (`gp_registers`, `dc_registers`, `vp_registers`, `fp_registers`) and mode/power helpers declared for implementation elsewhere (`gx_set_mode`, `gx_blank_display`, `gx_powerdown`, `gx_powerup`); `gx_line_delta()` and `gx_frame_buffer_size()` are core sizing helpers used by the driver.
- Study note: VP/FP register spaces are treated as 64-bit spaced but only low 32 bits are accessed/restored; that assumption is documented here and shapes suspend/resume code.

## `sources/bpf-next/drivers/video/fbdev/geode/gxfb_core.c`
- Main fbdev PCI driver for Geode GX/GX2-style hardware; it chooses OLPC DCON vs generic mode tables, validates fb vars, maps BAR0-3, sets mode, and wires suspend/resume through `gx_powerdown()`/`gx_powerup()`.
- Important symbols/config: module params `mode_option`, `vram`, `vt_switch`; `gxfb_check_var()` allows 8/16/32bpp but caps >1280x1024 to 16bpp; `gxfb_map_video_memory()` programs `DC_GLIU0_MEM_OFFSET` after mapping framebuffer/GP/DC/VP regions.
- Risks/study notes: `gxfb_resume()` returns on `gx_powerup()` failure without `console_unlock()`, which is a visible lock-handling bug; probe never checks the return from `gxfb_check_var()` before `gxfb_set_par()`; the driver depends on firmware-emulated PCI layout exactly matching the BAR assumptions in the file header.

## `sources/bpf-next/drivers/video/fbdev/geode/lxfb.h`
- Register/ABI header for Geode LX framebuffer support; defines `struct lxfb_par`, output flags (`OUTPUT_CRT`, `OUTPUT_PANEL`), register save areas, and inline MMIO accessors.
- Important configuration details include `lx_get_pitch()` (8-byte pitch alignment), expanded DC/VP register maps, palette/filter/coefficient save buffers, and MSR bitfields for dot PLL, output selection, and spare tuning knobs.
- Integration role: this is the shared contract used by `lxfb_core.c` and `lxfb_ops.c`; the suspend/resume logic depends on the large saved register arrays declared here.

## `sources/bpf-next/drivers/video/fbdev/geode/lxfb_core.c`
- Top-level Geode LX fbdev PCI driver; handles mode database selection, runtime options (`mode_option`, `noclear`, `nopanel`, `nocrt`, `vram`, `vt_switch`), BAR mapping, output selection, and framebuffer registration.
- Key path is `lxfb_probe()` → `lxfb_map_video_memory()` → output mask setup in `par->output` → `fb_find_mode()` → `lxfb_check_var()`/`lxfb_set_par()`; hardware programming is delegated to `lx_set_mode()`, `lx_set_palette_reg()`, and `lx_blank_display()`.
- Risks/study notes: `lxfb_resume()` has the same missing-`console_unlock()` error path as `gxfb_resume()`; probe allows `nopanel` and `nocrt` to disable all outputs with no guard; framebuffer mapping uses plain `ioremap()` rather than WC mapping, which may matter for performance but not correctness.

## `sources/bpf-next/drivers/video/fbdev/geode/lxfb_ops.c`
- Hardware programming and power-management implementation for Geode LX: PLL selection, display disable/enable sequencing, full mode programming, palette writes, blanking, and register save/restore across suspend.
- Important symbols are `pll_table[]`, `lx_set_dotpll()`, `lx_set_clock()`, `lx_set_mode()`, `lx_blank_display()`, plus the save/restore helpers that copy GP/DC/VP/FP state and large filter/palette/coefficient memories.
- Risks/study notes: several busy-wait loops have no timeout (`GP_BLT_STATUS` polling); mode programming and restore paths rely on undocumented MSR bits and hardcoded defaults; save/restore uses raw copies from MMIO regions and intentionally skips some registers, so resume behavior is tightly tied to this exact hardware model.

## `sources/bpf-next/drivers/video/fbdev/geode/suspend_gx.c`
- Suspend/resume backend for Geode GX: saves MSRs/register blocks/palette, powers display logic down, restores PLL/register state, then re-enables graphics.
- Important functions are `gx_save_regs()`, `gx_set_dotpll()`, the three staged restore helpers, and the public `gx_powerdown()`/`gx_powerup()` entry points used by `gxfb_core.c`.
- Risks/study notes: restore logic deliberately omits a set of volatile/reserved registers; BLT-idle and PLL-lock waits are polling-based; the file assumes the `gxfb.h` register layout and saved-array sizes are exact.

## `sources/bpf-next/drivers/video/fbdev/geode/video_cs5530.c`
- CS5530 video-device backend for GX1: selects nearest PLL entry, programs display config bits for CRT/panel routing, and implements DPMS-style blanking.
- Important symbols are `cs5530_pll_table[]`, `cs5530_set_dclk_frequency()`, `cs5530_configure_display()`, `cs5530_blank_display()`, and the exported `cs5530_vid_ops` vtable consumed by `gx1fb_core.c`.
- Study notes: mode support is table-driven rather than computed; panel enablement is inferred from `par->panel_x > 0`; blanking logic drops flat-panel power on full powerdown only when both syncs are disabled.

## `sources/bpf-next/drivers/video/fbdev/geode/video_cs5530.h`
- Pure register-definition header for the CS5530 video block; exposes offsets and bit masks for video config, display config, palette, and dot-clock programming.
- Integration role is ABI-like: `video_cs5530.c` uses these constants directly, while `gx1fb_core.c` only consumes the higher-level ops table.
- Study note: most fields are low-level policy knobs (sync polarity, DAC/panel power, palette bypass, pixel format); this file is the authoritative map for CS5530 register semantics visible in this subset.

## `sources/bpf-next/drivers/video/fbdev/geode/video_gx.c`
- GX video-processor backend used by the Geode GX driver: selects PLL tables based on CPU stepping, configures CRT/TFT output registers and MSRs, and handles blanking.
- Important functions are `gx_set_dclk_frequency()`, `gx_configure_tft()`, `gx_configure_display()`, and `gx_blank_display()`; dependencies include `gxfb.h`, `asm/msr.h`, and `linux/cs5535.h`.
- Risks/study notes: `PREDIV2` is visibly defined to the POSTDIV3 bit, which looks like a typo-level hardware bug risk; TFT setup relies on undocumented/hardcoded values (`0x0F100000`, `FP_DFC_NFI`); comments around gamma in `gx_configure_display()` do not read cleanly against the `VP_MISC_GAM_EN` write.

## `sources/bpf-next/drivers/video/fbdev/goldfishfb.c`
- Platform fbdev driver for the Goldfish virtual framebuffer; allocates a double-height DMA-coherent backing store, exposes 16bpp truecolor, supports rotation, panning, blanking, and interrupt-driven base updates.
- Important flow is `goldfish_fb_probe()` reading device geometry registers, allocating coherent memory, programming `FB_SET_BASE`/`FB_SET_ROTATION`/`FB_SET_BLANK`, and waiting for `FB_INT_BASE_UPDATE_DONE` in `goldfish_fb_pan_display()`.
- Risks/study notes: interrupt handler reads status but never explicitly acknowledges it in this file, so it depends on device semantics; `pan_display()` times out with only a log and still returns success; `check_var()` is intentionally rigid and only permits constrained rotation/pan shapes.

## `sources/bpf-next/drivers/video/fbdev/grvga.c`
- fbdev driver for Aeroflex Gaisler SVGACTRL; it parses built-in or custom modes, maps controller registers, allocates or maps framebuffer memory, supports y-panning, and programs timing/format registers directly.
- Important symbols are `struct grvga_regs`, `grvga_modedb`, `grvga_parse_custom()`, `grvga_check_var()`, `grvga_set_par()`, and the simple CLUT/pseudo-palette handling in `grvga_setcolreg()`.
- Risks/study notes: `grvga_check_var()` switches on `info->var.bits_per_pixel` instead of `var->bits_per_pixel`, so validation can use stale state; custom-mode parsing appears to pass the `custom...` prefix straight into numeric parsing; framebuffer memory allocated via `__get_free_pages()` is later freed with `kfree()`, which is a clear lifetime bug.

## `sources/bpf-next/drivers/video/fbdev/gxt4500.c`
- PCI fbdev driver for IBM GXT4500/6500/4000/6000 adapters; computes PLL settings, programs display timing generator/RAMDAC/window-attribute tables, supports panning and blanking, and uses direct framebuffer aperture access.
- Key symbols are `struct gxt4500_par`, `calc_pll()`, `gxt4500_var_to_par()`, `gxt4500_set_par()`, the large register map/macros, and the card-specific `cardinfo[]` reference-clock table.
- Study notes: mode validation only accepts non-interlaced modes and limited pixel formats; all WAT entries are programmed identically so window-ID content is effectively ignored; the probe path relies on firmware/boot state until `gxt4500_set_par()` is called during initialization.

## `sources/bpf-next/drivers/video/fbdev/hecubafb.c`
- Monochrome deferred-I/O fbdev driver for Hecuba/Apollo e-paper hardware; framebuffer writes land in system RAM and deferred callbacks push a full-screen image to a board-specific low-level transport.
- Important integration point is `struct hecuba_board` from `<video/hecubafb.h>`: this file is board-agnostic and only knows `set_data`, `set_ctl`, `wait_for_ack`, `init`, and optional `remove`; `apollo_send_command()`/`apollo_send_data()` implement the device protocol.
- Risks/study notes: every damage callback triggers a full-screen refresh, so partial updates are intentionally ignored; if `board->init()` fails after registration, the error path does not unregister the framebuffer or clean up deferred I/O; display dimensions and 1bpp layout are hardcoded (`600x800`).

## `sources/bpf-next/drivers/video/fbdev/hgafb.c`
- Legacy Hercules Graphics Adapter fbdev driver with global single-device state; handles hardware detection, mode switching between text/graphics, y-panning, blanking, and software fill/copy/image ops on mapped mono VRAM.
- Important symbols are the HGA register constants, `hga_card_detect()`, `hga_txt_mode()`, `hga_gfx_mode()`, `HGA_ROWADDR()`, and the fb ops that manually operate on interleaved Hercules memory layout.
- Risks/study notes: `hgafb_fillrect()` has an obvious broken `ROP_XOR` path that only flips one byte per row; copy/blit helpers use generic memory ops on `__iomem` pointers; the whole driver is singleton/global, so it is not structured for multiple adapters or clean separation of state.

## `sources/bpf-next/drivers/video/fbdev/hitfb.c`
- Platform fbdev driver for the Hitachi HD64461 LCD controller; exposes 8bpp pseudocolor or 16bpp RGB565, supports y-panning, DPMS-style blanking, and uses the controller’s bitblt engine for fill/copy acceleration.
- Important functions are the low-level register wrappers, `hitfb_accel_*()` helpers, `hitfb_check_var()`, `hitfb_set_par()`, `hitfb_pan_display()`, and `hitfb_setcolreg()`; hardware register definitions come from `asm/hd64461.h`.
- Study notes: address math is built around fixed `WIDTH 640`, so stride assumptions are strong; the driver treats MMIO/VRAM offsets as directly addressable physical mappings rather than performing local mapping here; suspend/resume simply blanks/unblanks and toggles controller standby bits.

## `sources/bpf-next/drivers/video/fbdev/hpfb.c`
- HP300 Topcat/Catseye framebuffer driver using DIO probing plus a special internal-Topcat path; exposes pseudocolor packed pixels, hardware colormap programming, blitter-backed fill/copy, and simple blank/sync support.
- Important symbols are the Topcat/Catseye register offsets, `topcat_blit()`, `hpfb_setcolreg()`, `hpfb_init_one()`, and the DIO probe/remove table; the singleton `fb_info` and globals (`fb_regs`, `fb_bitmask`) hold all live state.
- Risks/study notes: design is global/single-instance and merges internal + DIO discovery into one codepath; module exit only unregisters the DIO driver, so the internal-topcat init path deserves scrutiny for teardown symmetry; blitter waits are polling-only and hardware capability is inferred by writing test data into the framebuffer.

## `sources/bpf-next/drivers/video/fbdev/i740_reg.h`
- Register map header for Intel i740: VGA extension ports, PLL/DDC registers, cursor registers, FIFO controls, interrupts, and 2D BitBLT command/register definitions.
- Integration role is foundational ABI: `i740fb.c` uses these constants to synthesize VGA state, set clocks, drive DDC over GPIO-like registers, and program blanking/start address/fifo watermarks.
- Study note: this header captures both classic VGA indexed-register space and memory-mapped acceleration registers, so it is the key cross-reference when reading `i740fb.c`’s mixed MMIO/VGA programming style.

## `sources/bpf-next/drivers/video/fbdev/i740fb.c`
- Full PCI fbdev driver for Intel i740; probes VRAM/MMIO, detects SDRAM vs SGRAM, optionally reads EDID over a bit-banged DDC bus, computes clocks/FIFO thresholds, synthesizes VGA + extended register state, and supports panning/blanking/suspend.
- Important pieces are `struct i740fb_par`, DDC helpers (`i740fb_setup_ddc_bus()`), mode translation in `i740fb_decode_var()`, clock calculation in `i740_calc_vclk()`, hardware programming in `i740fb_set_par()`, and the legacy VGA protect/unprotect sequencing.
- Risks/study notes: probe registers the framebuffer without explicitly calling `i740fb_set_par()`, so initial hardware state may depend on firmware until a later modeset; every `set_par()` clears the full VRAM with `memset_io()`; suspend/resume behavior is gated by `ref_count`, so correctness depends on fb open/release usage matching actual active users.

## `sources/bpf-next/drivers/video/fbdev/i810/Makefile`
- Build manifest for the Intel 810/815 fbdev driver; always builds `i810_main.o` and `i810_accel.o`, then selects either `i810_gtf.o` or `i810_dvt.o` based on `CONFIG_FB_I810_GTF`.
- `CONFIG_FB_I810_I2C` conditionally adds `i810-i2c.o`, so EDID/DDC support is a build-time optional feature rather than unconditional core logic.
- Integration role: this file explains the source-level split of timing generation vs acceleration vs optional I2C support, which matters when tracing symbol origins across the i810 subset.

## `sources/bpf-next/drivers/video/fbdev/i810/i810-i2c.c`
- Optional I2C/DDC support for i810fb implemented with `i2c-algo-bit`; it exposes three GPIO-backed channels (`GPIOA`, `GPIOB`, `GPIOC`), registers adapters, and probes EDID from the requested connector or firmware fallback.
- Important functions are the bit-bang line controls (`i810i2c_setscl/setsda/getscl/getsda`), `i810_setup_i2c_bus()`, `i810_create_i2c_busses()`, `i810_delete_i2c_busses()`, and `i810_probe_i2c_connector()`.
- Risks/study notes: `DEBUG` is hard-enabled in this file, so verbose EDID logs compile in by default; failure handling nulls `chan->par` as a deletion guard; connector probing falls back to firmware EDID when `conn >= ddc_num`, which couples runtime behavior to platform firmware quality.

## `sources/bpf-next/drivers/video/fbdev/i810/i810.h`
- Central header for i810fb: defines accelerator opcodes/ROP values, framebuffer/AGP/MMIO constants, power-management masks, cursor/ringbuffer flags, and the main per-device data structures.
- Important types are `struct mode_registers`, `struct state_registers`, `struct heap_data`, `struct i810fb_i2c_chan`, and `struct i810fb_par`; they show that the driver manages VGA state save/restore, AGP/GTT allocations, ringbuffer/cursor heaps, I2C channels, and multiple derived format/pitch fields.
- Study note: the header is heavily tied to legacy AGP-era hardware and raw register masks; many fields are low-level cached register images rather than abstract state, so most higher-level i810 code will be register-restore oriented rather than policy oriented.
