# Research: sources/bpf-next/drivers/tty/vt/vt.c

Source group: `group-003393-1cbc52b60d4c`
Grouped report: `Docs/researches/groups/group-003393-1cbc52b60d4c_research.md`

## `sources/bpf-next/drivers/tty/vt/vt.c`
- Purpose: core Linux VT implementation: terminal emulation, screen buffer management, Unicode-aware rendering, console switching, notifier plumbing, screen blanking, tty binding, font/palette control, and console driver registration/binding.
- Important symbols/config:
  - Global VT state: `vc_cons[]`, `fg_console`, `last_console`, `want_console`, `conswitchp`, `con_driver_map[]`, notifier list `vt_notifier_list`.
  - Unicode screen buffer subsystem: `vc_uniscr_*()` functions maintain optional per-cell Unicode memory alongside the legacy glyph buffer.
  - Rendering path:
    - `do_con_write()` is the main tty write entry.
    - `vc_translate_unicode()` decodes UTF-8 incrementally.
    - `vc_process_ucs()` uses `ucs_is_{zero,double}_width()` and `ucs_recompose()`.
    - `vc_get_glyph()` maps Unicode to font glyphs, with `ucs_get_fallback()` on miss.
    - `vc_con_write_normal()` writes glyphs, handles double-width padding, and updates Unicode shadow state.
  - Escape/control parsing:
    - state machine `enum vc_ctl_state`
    - `do_con_trol()`, `handle_ascii()`, `handle_esc()`, `csi_ECMA()`, `csi_DEC()`, `csi_m()`, `csi_RSB()`
    - alternate screen support `enter_alt_screen()` / `leave_alt_screen()`
  - Screen/console management: scrolling, resize (`vc_do_resize()`), redraw, selection-safe cursor handling, blank/unblank, palette/font operations, `/dev/ttyN` tty ops.
  - Init path: `con_init()` sets up initial consoles; `vty_init()` registers tty0, vcs, tty driver, keyboard, console map.
  - Tunables: `default_utf8`, `global_cursor_default`, `cur_default`, `consoleblank`, color params, underline/italic colors.
- Dependencies:
  - `keyboard.c` for keyboard mode bits, LEDs, sound, and keyboard init.
  - `selection.c`, `vc_screen.c`, `ucs.c`, console map/font APIs, low-level console driver callbacks via `struct consw`.
  - TTY, workqueue, timer, notifier, sysfs, palette/font infrastructure.
- Integration role: central coordinator of the VT stack. It turns tty byte streams into screen state, exports VT devices and sysfs, and arbitrates between generic VT logic and low-level console drivers.
- Risks:
  - Very concurrency-sensitive: `console_lock`, workqueue callbacks, timers, tty paths, and notifier callbacks all intersect.
  - Unicode correctness depends on coordination between UTF-8 decoding, width rules, recomposition, fallback glyph lookup, and optional `vc_uni_lines`.
  - Alternate screen and resize handling must keep legacy screen buffer and Unicode shadow buffer consistent.
  - Many legacy interfaces remain for compatibility (`TIOCLINUX`, palette escapes, font ioctls, `/dev/vcs*` semantics), increasing regression surface.
- Study notes:
  - Best entry points: `do_con_write()` for data path, `console_callback()` for deferred state changes, `vc_do_resize()` for buffer lifecycle, `csi_*` handlers for terminal semantics.
  - This file uses the optional Unicode shadow buffer as the source of truth for semantics when the visible glyph buffer is lossy; that design explains many seemingly redundant updates.
