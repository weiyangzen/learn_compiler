# Research: sources/bpf-next/drivers/video/fbdev/core/fbcon.c

Source group: `group-003483-a824dd77208f`
Grouped report: `Docs/researches/groups/group-003483-a824dd77208f_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fbcon.c`
- Purpose: main framebuffer console implementation (`struct consw fb_con`) that binds Linux virtual consoles to `fb_info` devices, manages console-to-fb mapping, font/palette/cursor state, scrolling, blanking, rotation selection, takeover/unbind, and sysfs knobs for fbcon-specific controls.
- Important state/symbols: global `fb_display[MAX_NR_CONSOLES]`, `fbcon_registered_fb[FB_MAX]`, `con2fb_map[]`, `info_idx`, `logo_shown`, `first_fb_vc/last_fb_vc`, `deferred_takeover`, `fbcon_cursor_blink`; lifecycle helpers `fbcon_open()`, `fbcon_release()`, `set_con2fb_map()`, `fbcon_init()/deinit()/switch()/blank()/resize()`, exported hooks `fbcon_update_vcs()`, `fbcon_modechange_possible()`.
- Configuration paths: heavy `#ifdef` use for `CONFIG_FRAMEBUFFER_CONSOLE_ROTATION`, `..._DEFERRED_TAKEOVER`, `..._DETECT_PRIMARY`, `CONFIG_FB_TILEBLITTING`, `CONFIG_VT_HW_CONSOLE_BINDING`, `CONFIG_LOGO`; boot args parsed by `fb_console_setup()` include `font:`, `map:`, `vc:`, `rotate:`, `margin:`, `nodefer`, logo options.
- Dependencies/integration: sits between VT core (`vc_data`, `do_take_over_console`, `update_screen`) and fbdev (`fb_set_var`, `fb_blank`, `fb_pan_display`, `fbops` callbacks). Delegates drawing to `fbcon_bitops` selected by rotation/tileblit mode, uses font helpers, logo helpers, workqueues for cursor blink, and switcheroo hooks for PCI fb devices.
- Risks: file-level FIXME explicitly calls out broken locking versus `fb_lock/unlock`; many paths rely on `console_lock` discipline and tolerate partially initialized `fbcon_par`; several `fb_set_par()` errors are only logged; mapping/unbind/takeover logic is stateful and easy to regress across multi-fb systems.
- Study notes: understand this file by following 1. registration/takeover (`fbcon_fb_registered`, `do_fbcon_takeover`), 2. per-console init/switch (`fbcon_startup`, `fbcon_init`, `fbcon_switch`), 3. rendering path (`fbcon_clear`, `fbcon_putcs`, `fbcon_scroll`), 4. mode/rotation updates (`fbcon_modechanged`, `fbcon_set_all_vcs`).
