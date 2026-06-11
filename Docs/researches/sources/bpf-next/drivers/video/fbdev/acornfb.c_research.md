# Research: sources/bpf-next/drivers/video/fbdev/acornfb.c

Source group: `group-003477-08a84b3bdfd6`
Grouped report: `Docs/researches/groups/group-003477-08a84b3bdfd6_research.md`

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
