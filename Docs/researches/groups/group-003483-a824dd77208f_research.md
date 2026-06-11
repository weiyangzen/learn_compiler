## `sources/bpf-next/drivers/video/fbdev/core/fbcon.c`
- Purpose: main framebuffer console implementation (`struct consw fb_con`) that binds Linux virtual consoles to `fb_info` devices, manages console-to-fb mapping, font/palette/cursor state, scrolling, blanking, rotation selection, takeover/unbind, and sysfs knobs for fbcon-specific controls.
- Important state/symbols: global `fb_display[MAX_NR_CONSOLES]`, `fbcon_registered_fb[FB_MAX]`, `con2fb_map[]`, `info_idx`, `logo_shown`, `first_fb_vc/last_fb_vc`, `deferred_takeover`, `fbcon_cursor_blink`; lifecycle helpers `fbcon_open()`, `fbcon_release()`, `set_con2fb_map()`, `fbcon_init()/deinit()/switch()/blank()/resize()`, exported hooks `fbcon_update_vcs()`, `fbcon_modechange_possible()`.
- Configuration paths: heavy `#ifdef` use for `CONFIG_FRAMEBUFFER_CONSOLE_ROTATION`, `..._DEFERRED_TAKEOVER`, `..._DETECT_PRIMARY`, `CONFIG_FB_TILEBLITTING`, `CONFIG_VT_HW_CONSOLE_BINDING`, `CONFIG_LOGO`; boot args parsed by `fb_console_setup()` include `font:`, `map:`, `vc:`, `rotate:`, `margin:`, `nodefer`, logo options.
- Dependencies/integration: sits between VT core (`vc_data`, `do_take_over_console`, `update_screen`) and fbdev (`fb_set_var`, `fb_blank`, `fb_pan_display`, `fbops` callbacks). Delegates drawing to `fbcon_bitops` selected by rotation/tileblit mode, uses font helpers, logo helpers, workqueues for cursor blink, and switcheroo hooks for PCI fb devices.
- Risks: file-level FIXME explicitly calls out broken locking versus `fb_lock/unlock`; many paths rely on `console_lock` discipline and tolerate partially initialized `fbcon_par`; several `fb_set_par()` errors are only logged; mapping/unbind/takeover logic is stateful and easy to regress across multi-fb systems.
- Study notes: understand this file by following 1. registration/takeover (`fbcon_fb_registered`, `do_fbcon_takeover`), 2. per-console init/switch (`fbcon_startup`, `fbcon_init`, `fbcon_switch`), 3. rendering path (`fbcon_clear`, `fbcon_putcs`, `fbcon_scroll`), 4. mode/rotation updates (`fbcon_modechanged`, `fbcon_set_all_vcs`).

## `sources/bpf-next/drivers/video/fbdev/core/fbcon.h`
- Purpose: shared internal interface for fbcon core and renderer backends.
- Important symbols: `struct fbcon_display` stores per-VC mode/font/scroll/rotation state; `struct fbcon_bitops` is the renderer vtable (`bmove`, `clear`, `putcs`, `cursor`, `update_start`, `rotate_font`); `struct fbcon_par` is per-`fb_info` runtime state including cached `var`, cursor work/state, rotation cache, and active `bitops`.
- Configuration hooks: `scrollmode` exists only with `CONFIG_FRAMEBUFFER_CONSOLE_LEGACY_ACCELERATION`; rotated font cache exists only with `CONFIG_FRAMEBUFFER_CONSOLE_ROTATION`; tileblit entrypoint is declared only under `CONFIG_FB_TILEBLITTING`.
- Dependencies/integration: includes VT/font/workqueue types and exposes helpers used across the fbcon split files: attribute decoding macros, `mono_col()`, `fb_scrollmode()`, `real_y()`, `get_attribute()`, `FBCON_SWAP()`.
- Risks: `FBCON_SWAP()` and `real_y()` are tiny but central correctness helpers; mistakes in these semantics would corrupt coordinates across all rotated/panned paths.
- Study notes: this header defines the contract that `fbcon.c` drives and `fbcon_{cw,ud,ccw}.c` implement.

## `sources/bpf-next/drivers/video/fbdev/core/fbcon_ccw.c`
- Purpose: `fbcon_bitops` backend for 270-degree software rotation (`FB_ROTATE_CCW`).
- Important symbols: `ccw_bmove`, `ccw_clear`, `ccw_putcs`, `ccw_clear_margins`, `ccw_cursor`, `ccw_update_start`; exported selector `fbcon_set_bitops_ccw()`.
- Dependencies/integration: depends on `par->rotated.buf` prepared by `fbcon_rotate_font()`, framebuffer pixmap helpers (`fb_get_buffer_offset`, `fb_pad_aligned_buffer`), fbops draw callbacks (`fb_copyarea`, `fb_fillrect`, `fb_imageblit`, optional `fb_cursor`), and `soft_cursor()` fallback.
- Rotation math: remaps text-space `(x,y)` to framebuffer coordinates using `GETVYRES()` and swaps glyph dimensions (`image.width = font.height`, `image.height = font.width * cnt`); cursor mask is built unrotated then rotated with `font_glyph_rotate_270()`.
- Risks: dynamic allocations in cursor/attribute paths use `GFP_ATOMIC`/`GFP_KERNEL`; failure just drops updates. Attribute handling is monochrome-only via `get_attribute()`, so bugs there affect underline/bold/reverse rendering. Correctness depends on `par->rotated.buf` being up to date.
- Study notes: compare with `fbcon_cw.c` and `fbcon_ud.c`; only the coordinate transforms and glyph packing differ materially.

## `sources/bpf-next/drivers/video/fbdev/core/fbcon_cw.c`
- Purpose: `fbcon_bitops` backend for 90-degree software rotation (`FB_ROTATE_CW`).
- Important symbols: `cw_bmove`, `cw_clear`, `cw_putcs`, `cw_clear_margins`, `cw_cursor`, `cw_update_start`; exported selector `fbcon_set_bitops_cw()`.
- Dependencies/integration: same integration pattern as CCW backend: rotated font cache, pixmap buffer helpers, fbops drawing primitives, and software cursor fallback.
- Rotation math: maps text rows to decreasing X (`vxres - (...)`) and columns to increasing Y; `cw_putcs()` streams glyphs forward through the string, unlike CCW/UD reverse traversal; cursor mask uses `font_glyph_rotate_90()`.
- Risks: alignment/pixmap calculations (`scan_align`, `buf_align`, `maxcnt`) are performance-critical and easy to break for uncommon font geometries; cursor state is mutable and reused across redraws.
- Study notes: good file to read first among rotation backends because its control flow is straightforward and mirrors the common backend shape.

## `sources/bpf-next/drivers/video/fbdev/core/fbcon_rotate.c`
- Purpose: maintains the rotated glyph cache used by software rotation backends.
- Important symbols: `fbcon_rotate_font()` checks whether source font or rotation changed, optionally syncs the device via `fbops->fb_sync`, then calls `font_data_rotate()` and updates `par->rotated.{fontdata,buf,bufsize,buf_rotate}`.
- Dependencies/integration: called through `bitops->rotate_font` from `fbcon_init()` and `fbcon_switch()`; relies on `font_data_rotate()` and `par->p->fontdata`.
- Risks: on rotation failure it frees the previous buffer and clears the cache, so callers need to handle fallback; this is why `fbcon.c` resets rotation to `FB_ROTATE_UR` if `rotate_font()` fails.
- Study notes: small file, but it is the pivot between font ownership in core fbcon and pixel layout in rotated renderers.

## `sources/bpf-next/drivers/video/fbdev/core/fbcon_rotate.h`
- Purpose: rotation helper header for framebuffer console backends.
- Important symbols: `GETVYRES()`/`GETVXRES()` choose visible vs virtual dimensions based on scroll mode and xpan availability; `fbcon_rotate_font()` declaration; backend selectors `fbcon_set_bitops_{cw,ud,ccw}` or no-op stubs when rotation support is disabled.
- Dependencies/integration: included by `fbcon.c` and rotation backend files; its macros encode the coupling between scrolling mode and rotation coordinate systems.
- Risks: `GETVXRES/GETVYRES` subtly depend on `fb_scrollmode()` semantics; wrong selection would break cursor/pan math only in some modes, making regressions hard to spot.
- Study notes: read together with `fbcon.h` to understand how scroll mode affects rotated addressing.

## `sources/bpf-next/drivers/video/fbdev/core/fbcon_ud.c`
- Purpose: `fbcon_bitops` backend for 180-degree software rotation (`FB_ROTATE_UD`).
- Important symbols: `ud_bmove`, `ud_clear`, `ud_putcs`, `ud_cursor`, `ud_update_start`; exported selector `fbcon_set_bitops_ud()`.
- Dependencies/integration: same renderer contract as the other rotation files, but includes both aligned and unaligned glyph packers (`ud_putcs_aligned`, `ud_putcs_unaligned`) because 180-degree output can require bit shifts when font width is not byte-aligned.
- Rotation math: maps both X and Y to mirrored coordinates via `vxres/vyres - (...)`; cursor mask is rotated with `font_glyph_rotate_180()`.
- Risks: unaligned packing path is more complex than CW/CCW and therefore higher risk for bit-order bugs; attribute emulation does in-place style transforms on rotated glyph bytes.
- Study notes: this is the most intricate of the rotation backends due to byte-shift handling.

## `sources/bpf-next/drivers/video/fbdev/core/fbcvt.c`
- Purpose: computes VESA CVT timings from requested resolution/refresh parameters.
- Important symbols: private `struct fb_cvt_data`; helper stages `fb_cvt_hperiod`, `fb_cvt_hblank`, `fb_cvt_vtotal`, `fb_cvt_pixclock`, `fb_cvt_aspect_ratio`; public entrypoint `fb_find_mode_cvt()`.
- Configuration/behavior: supports reduced blanking, margins, and interlaced modes through `FB_CVT_FLAG_*`; warns when input is nonstandard (aspect ratio, refresh rate, reduced-blanking expectations) but still often computes a mode and marks `status`.
- Dependencies/integration: used from `modedb.c` when a mode string includes `M`/`R`/`m`; outputs a populated `struct fb_videomode`.
- Risks: all math is integer-based and spec-derived, so rounding behavior matters; function returns `1` for invalid input and `0` for success, which is easy to misread.
- Study notes: useful as a standalone timing generator; the code is formula-heavy but mostly linear.

## `sources/bpf-next/drivers/video/fbdev/core/fbmem.c`
- Purpose: core fbdev registry and mode-management layer; owns `registered_fb[]`, `/dev/fb*` class lifecycle, common helpers for color depth, pixmap staging, panning, blanking, registration/unregistration, and suspend coordination.
- Important symbols: `register_framebuffer()/unregister_framebuffer()`, `devm_register_framebuffer()`, `get_fb_info()/put_fb_info()`, `fb_set_var()`, `fb_pan_display()`, `fb_blank()`, `fb_set_suspend()`, globals `fb_class`, `registered_fb[]`, `num_registered_fb`, `registration_lock`.
- Dependencies/integration: bridges low-level fb drivers and fbcon. Registration calls `fb_device_create()`, updates modelists, and finally `fbcon_fb_registered()`. Unregistration unbinds console state, destroys sysfs device, notifies fbcon, and drops the final refcount.
- Concurrency/build notes: protected by `registration_lock` plus per-`fb_info` locks; module/init path creates class, procfs, chrdev, and then calls `fb_console_init()`. `fb_set_var()` also consults fbcon requirements through `fbcon_get_requirement()`.
- Risks: `fb_set_var()` mutates `info->var` before `fb_set_par()` and rolls back on failure; capability checking depends on driver-implemented `fb_get_caps`; lifetime/refcount bugs here would affect all fbdev clients. `do_register_framebuffer()` assumes driver-populated `fb_info` is internally consistent.
- Study notes: this is the central fbdev subsystem file; read it before fbcon if you want the device-model and mode-setting context.

## `sources/bpf-next/drivers/video/fbdev/core/fbmon.c`
- Purpose: monitor/EDID and timing helper code, including EDID validation/parsing, mode database generation, monitor-spec extraction, generalized timing formula (GTF), validation, and optional videomode conversions.
- Important symbols: EDID pipeline `edid_checksum()`, `fb_parse_edid()`, `fb_edid_to_monspecs()`, `fb_create_modedb()`, `fb_destroy_modedb()`; timing helpers `fb_get_mode()`, `fb_validate_mode()`; optional `fb_videomode_from_videomode()` and `of_get_fb_videomode()`.
- Configuration paths: most functionality is under `CONFIG_FB_MODE_HELPERS`; DT conversion helpers require `CONFIG_VIDEOMODE_HELPERS` and `CONFIG_OF`; firmware EDID accessor depends on `CONFIG_FIRMWARE_EDID`.
- Dependencies/integration: consumes EDID layout macros from `../edid.h`, standard mode tables (`vesa_modes`, `dmt_modes`), and publishes `fb_monspecs`/`fb_videomode` data used by fbdev drivers and mode selection logic.
- Risks: EDID fixup database silently rewrites known-broken monitor blocks; a lot of parsing trusts exact EDID layout macros; fallback limit estimation derives monitor bounds from generated modes, which is approximate.
- Study notes: there are two major halves here: 1. EDID parsing/database construction, 2. GTF timing synthesis. They are related but separable.

## `sources/bpf-next/drivers/video/fbdev/core/fbsysfs.c`
- Purpose: sysfs attribute implementation for framebuffer devices (`fb%d`) and their mutable mode/state controls.
- Important symbols: `activate()` wraps `fb_set_var()` + `fbcon_update_vcs()`. Attributes include `mode`, `modes`, `bits_per_pixel`, `rotate`, `virtual_size`, `pan`, `blank`, `state`, `stride`, `name`; device creation/destruction is via `fb_device_create()` / `fb_device_destroy()`.
- Dependencies/integration: uses `fb_info->modelist`, `fb_new_modelist()`, `fb_blank()`, `fb_pan_display()`, `fb_set_suspend()`, and fbcon synchronization via `console_lock()` plus `fbcon_fb_blanked()` / `fbcon_update_vcs()`.
- Concurrency notes: mutable operations generally take `console_lock`, and some also `lock_fb_info()`. `activate()` explicitly forces modesets with `FB_ACTIVATE_FORCE`.
- Risks: `store_modes()` replaces the whole modelist from raw binary input; `store_console()` / `store_cursor()` and corresponding show functions are stubbed out, so those sysfs files are placeholders. Comments in `fbcon.c` mention `fbsysfs.c` historically missing proper fb locking, so this file is part of the locking-sensitive surface.
- Study notes: useful for understanding the user-facing management plane of fbdev beyond ioctls.

## `sources/bpf-next/drivers/video/fbdev/core/modedb.c`
- Purpose: static mode database plus generic mode selection, conversion, and modelist management utilities.
- Important symbols: built-in `modedb[]`, optional `vesa_modes[]` and `dmt_modes[]`; selection/conversion APIs `fb_find_mode()`, `fb_try_mode()`, `fb_var_to_videomode()`, `fb_videomode_to_var()`, `fb_match_mode()`, `fb_find_best_mode()`, `fb_find_nearest_mode()`, `fb_add_videomode()`, `fb_delete_videomode()`, `fb_destroy_modelist()`, `fb_find_best_display()`.
- Configuration paths: VESA/DMT helper tables are compiled under `CONFIG_FB_MODE_HELPERS`; `fb_find_mode()` can invoke CVT generation through `fb_find_mode_cvt()`.
- Dependencies/integration: sits above driver `fb_check_var()` and below user mode strings / EDID-derived modelists; `fbmem.c`, `fbmon.c`, and sysfs mode handling all rely on these helpers.
- Risks: mode-string parser in `fb_find_mode()` is compact and stateful; return codes are semantic (`1` exact, `2` refresh ignored, `3` default, `4` any valid, `5` best-fit), so callers must not treat nonzero uniformly if they care which fallback happened.
- Study notes: the file mixes immutable tables with generic algorithms; focus on helper APIs rather than memorizing the database contents.

## `sources/bpf-next/drivers/video/fbdev/core/softcursor.c`
- Purpose: generic software cursor fallback for fbdev consoles when hardware cursor support is absent or fails.
- Important symbols: `soft_cursor()` builds a temporary `fb_image` buffer in `par->cursor_src`, applies cursor `ROP_XOR` or `ROP_COPY` against the provided mask, pads into the device pixmap buffer, and calls `fb_imageblit`.
- Dependencies/integration: invoked from rotation backends after `fbops->fb_cursor` failure; uses `fb_get_buffer_offset()` and `fb_pad_aligned_buffer()`, and stores persistent scratch state in `fbcon_par`.
- Risks: allocation is `GFP_ATOMIC` and failure returns `-ENOMEM`, effectively skipping cursor update; relies on `info->state == FBINFO_STATE_RUNNING`; buffer resizing path must stay consistent with `cursor->image` dimensions.
- Study notes: small file, but important for understanding why cursor rendering still works on minimal drivers.

## `sources/bpf-next/drivers/video/fbdev/core/svgalib.c`
- Purpose: shared VGA/SVGA helper library for text/tile modes, register programming, format matching, and PLL/timing computation for VGA-like fb drivers.
- Important symbols: multi-register writers `svga_wcrt_multi()` / `svga_wseq_multi()`, default register initializers, text/tile helpers (`svga_settile`, `svga_tilecopy`, `svga_tilefill`, `svga_tileblit`, `svga_tilecursor`, `svga_get_tilemax`), PLL/timing helpers (`svga_compute_pll`, `svga_check_timings`, `svga_set_timings`), format matcher `svga_match_format`.
- Dependencies/integration: operates directly on VGA I/O helpers (`vga_wcrt`, `vga_rseq`, etc.), `struct svga_*` descriptor tables from `<linux/svga.h>`, and framebuffer memory for tile/text mode.
- Risks: register programming is low-level and hardware-facing; `svga_regset_size()` and timing bound checks prevent overflowing split-register fields, so descriptor correctness is critical. Tile helpers assume specific text-mode layout derived from `type_aux`.
- Study notes: this file is more of a reusable backend toolkit than a subsystem core; good reference when reading VGA-class fb drivers.

## `sources/bpf-next/drivers/video/fbdev/core/syscopyarea.c`
- Purpose: exported wrapper that performs packed-pixel copy operations on virtual-memory framebuffers.
- Important symbols: `sys_copyarea()` checks `FBINFO_VIRTFB` and warns once if absent, then delegates to `fb_copyarea()`.
- Dependencies/integration: includes generated/templated software renderer support via `sysmem.h` and `fb_copyarea.h`; behavior can change with `CONFIG_FB_SYS_REV_PIXELS_IN_BYTE`.
- Risks: intentionally thin wrapper; the main risk is misuse on non-virtual framebuffers, which only emits a warning.
- Study notes: this 2025 file is a modernized frontend around shared software copy logic, not an implementation of the algorithm itself.

## `sources/bpf-next/drivers/video/fbdev/core/sysfillrect.c`
- Purpose: exported wrapper that performs packed-pixel fill operations on virtual-memory framebuffers.
- Important symbols: `sys_fillrect()` mirrors `sys_copyarea()`: warn once unless `FBINFO_VIRTFB`, then call `fb_fillrect()`.
- Dependencies/integration: uses `sysmem.h` and `fb_fillrect.h`; honors `CONFIG_FB_SYS_REV_PIXELS_IN_BYTE` for pixel ordering.
- Risks: same surface as `syscopyarea.c`—correctness lives in the shared helper implementation, while this file mainly enforces intended framebuffer type.
- Study notes: paired with `syscopyarea.c`; together they expose software rendering entrypoints for virtual-memory fb drivers.
