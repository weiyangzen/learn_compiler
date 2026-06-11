## `sources/bpf-next/drivers/tty/tty_io.c`
- Core tty VFS/lifecycle hub: defines default termios, global driver registry, `file_operations` for normal/console/hung-up ttys, and the main open/read/write/poll/release paths.
- Important symbols: `tty_std_termios`, `tty_drivers`, `tty_mutex`, `tty_read()`/`tty_write()` via ldisc callbacks, `__tty_hangup()`, `tty_init_dev()`, `release_tty()`, `alloc_tty_struct()`, `tty_register_driver()`/`tty_register_device()`. It depends heavily on ldisc, job-control, tty_port, cdev/device, proc, and sysctl code.
- Risks/study notes: this file is mostly state-machine and lifetime management; locking spans `tty_mutex`, legacy tty lock, `ldisc_sem`, `files_lock`, `ctrl.lock`, and `termios_rwsem`. Hung-up `f_op` swapping, pty pairing, reopen rules, and termios save/restore are the highest-risk areas.

## `sources/bpf-next/drivers/tty/tty_ioctl.c`
- Implements non-job-control tty ioctls, mostly termios mutation/query, flow control, flush, and legacy `termio`/`sgtty` compatibility.
- Important symbols: `tty_chars_in_buffer()`, `tty_write_room()`, `tty_driver_flush_buffer()`, `tty_unthrottle()`, `tty_set_termios()`, `set_termios()`, `tty_mode_ioctl()`, `tty_perform_flush()`, `n_tty_ioctl_helper()`. The weak user/kernel conversion helpers define the ABI edge for `termio`, `termios`, and `termios2`.
- Risks/study notes: concurrency is shaped by `termios_rwsem` plus `atomic_write_lock`; the legacy ioctl paths preserve old ABI behavior and quirks. `ADDRB` is explicitly excluded from generic termios updates, so RS485-style behavior is intentionally delegated elsewhere.

## `sources/bpf-next/drivers/tty/tty_jobctrl.c`
- Handles controlling-tty/session/process-group semantics for POSIX job control, plus `TIOC*` ioctls related to ctty ownership and foreground pgrp/session IDs.
- Important symbols: `__tty_check_change()`, `tty_check_change()`, `tty_open_proc_set_tty()`, `session_clear_tty()`, `tty_signal_session_leader()`, `disassociate_ctty()`, `tiocsctty()`, `tiocgpgrp()`, `tiocspgrp()`, `tiocgsid()`. It integrates with task/session state, signal delivery, and tty control fields.
- Risks/study notes: correctness depends on careful interaction between `tasklist_lock`, `sighand->siglock`, `tty->ctrl.lock`, and RCU. The code intentionally blocks write-only opens from acquiring controlling-tty privileges.

## `sources/bpf-next/drivers/tty/tty_ldisc.c`
- Owns line-discipline registration and per-tty ldisc lifecycle: lookup, module pinning, open/close, change, hangup, release, and initial setup.
- Important symbols: global `tty_ldiscs[]` under `tty_ldiscs_lock`, `tty_ldisc_ref()`/`tty_ldisc_ref_wait()`, `tty_set_ldisc()`, `tty_ldisc_setup()`, `tty_ldisc_release()`, `tty_ldisc_hangup()`, `tty_ldisc_reinit()`, `tty_ldisc_autoload`. It is the bridge between tty I/O paths and individual ldisc modules.
- Risks/study notes: there are two lifetimes to track at once, module refs and active ldisc refs guarded by `ldisc_sem`. Error recovery is notable: failed ldisc changes restore the old ldisc, then fall back to `N_TTY`, then `N_NULL`.

## `sources/bpf-next/drivers/tty/tty_ldsem.c`
- Implements the custom ldisc semaphore: rwsem-like behavior with timeout support, writer priority, and no downgrade path.
- Important symbols: `struct ld_semaphore`, count bias encoding (`LDSEM_*`), reader/writer waiter lists, `ldsem_down_read()/down_write()`, trylock variants, and timeout handlers `down_read_failed()`/`down_write_failed()`. `tty_ldisc.c` relies on this for safe ldisc transitions.
- Risks/study notes: the algorithm is subtle atomic-state machinery, not a thin wrapper over standard rwsems. Timeout cleanup and reader wakeup after writer timeout are the easiest places to introduce regressions.

## `sources/bpf-next/drivers/tty/tty_mutex.c`
- Legacy tty mutex glue: wraps `tty->legacy_mutex` and ties lock ownership to temporary tty kref pinning.
- Important symbols: `tty_lock()`, `tty_lock_interruptible()`, `tty_unlock()`, `tty_lock_slave()`, `tty_unlock_slave()`, `tty_set_lock_subclass()`.
- Risks/study notes: callers must remember the lock also holds a tty reference. The slave helpers depend on stable pty pairing and intentionally avoid self-locking when `tty == tty->link`.

## `sources/bpf-next/drivers/tty/tty_port.c`
- Generic driver-facing `tty_port` helpers for receive/wakeup callbacks, device registration, open/close/hangup/shutdown, carrier handling, and xmit buffer management.
- Important symbols: `tty_port_default_client_ops`, `tty_port_init()/destroy()/put()`, `tty_port_register_device*()`, `tty_port_open()`, `tty_port_block_til_ready()`, `tty_port_close*()`, `tty_port_hangup()`, `tty_port_tty_get()/set()`. It is the main reusable layer real tty drivers build on.
- Risks/study notes: state spans `port->lock`, `port->mutex`, `buf_mutex`, and the tty lock. The open path may drop and reacquire the tty lock while waiting, and `port->count` versus `tty->count` mismatches are explicitly guarded because they are a common failure mode.

## `sources/bpf-next/drivers/tty/ttynull.c`
- Minimal null tty driver: exposes one unnumbered tty/console endpoint, accepts writes, and discards all output.
- Important symbols: `ttynull_port`, `ttynull_ops`, `ttynull_console`, `ttynull_init()`, `ttynull_exit()`. It uses `tty_port_open()/close()/hangup()`, `tty_std_termios`, and standard driver registration helpers.
- Risks/study notes: this is a good minimal example of tty core integration, but not of transport semantics. `write_room()` is a large constant and `write()` always succeeds, so it intentionally ignores backpressure and delivery concerns.

## `sources/bpf-next/drivers/tty/vcc.c`
- Sun4v virtual console concentrator driver: maps dynamic tty devices onto VIO/LDC-backed guest/control-domain console channels.
- Important symbols: `struct vcc_port`, global `vcc_table[]`, `vcc_get()/vcc_put()` exclusive/non-exclusive ref scheme, RX/TX timers, `vcc_probe()/vcc_remove()`, tty ops (`open/close/hangup/write/write_room/chars_in_buffer/break_ctl/install/cleanup`), and sysfs attributes `domain`/`break`.
- Risks/study notes: lifetime management is custom and busy-wait based (`udelay` loops around `refcnt`/`excl_locked`), so teardown/open/write races deserve close study. Removal uses synchronous `tty_vhangup()` plus exclusive ref acquisition to fence remaining users before freeing transport state.

## `sources/bpf-next/drivers/tty/vt/Makefile`
- Build logic for VT sources plus generated console/font/keymap assets.
- Important symbols/config: `obj-$(CONFIG_VT)`, `obj-$(CONFIG_CONSOLE_TRANSLATIONS)`, `FONTMAPFILE = cp437.uni`, host tool `conmakehash`, optional `GENERATE_KEYMAP`, optional `GENERATE_UCS_TABLES`, and `clean-files` for generated artifacts.
- Risks/study notes: generated files here directly shape visible console behavior. Re-enabling regeneration depends on host tools (`loadkeys`, Python) and can change shipped defaults, so reproducibility hinges on keeping generated outputs aligned with their source inputs.

## `sources/bpf-next/drivers/tty/vt/conmakehash.c`
- Host-side generator that parses a font map and emits the default console Unicode tables as C arrays.
- Important symbols: `unitable`, `unicount`, `getunicode()`, `addpair()`, and `main()`’s parser for glyph numbers, ranges, `idem`, and Unicode ranges. Output is `dfont_unicount[]` and `dfont_unitable[]`.
- Risks/study notes: it hardcodes a 256-glyph font model and caps each glyph at 255 Unicode mappings. Input errors abort the build with `EX_DATAERR`, so the data format is part of the build contract.

## `sources/bpf-next/drivers/tty/vt/consolemap.c`
- Implements VT translation/unimap handling: built-in translation tables, per-console Unicode-to-glyph maps, inverse translation, and user-facing translation/unimap mutation helpers.
- Important symbols: `translations[]`, `struct uni_pagedict`, `set_translate()`, `inverse_translate()`, `con_set/get_trans_*()`, `con_set/get_unimap()`, `con_set_default_unimap()`, `conv_uni_to_pc()`, `console_map_init()`. It consumes the generated `dfont_*` tables from `conmakehash`.
- Risks/study notes: user copies are intentionally kept outside `console_lock` to avoid faulting under console locking. Complexity is in shared/unshared `uni_pagedict` lifetime, inverse-map caches, and the 16-bit Unicode / max-512-glyph assumptions.

## `sources/bpf-next/drivers/tty/vt/defkeymap.map`
- Source data for the default VT keymap; optionally transformed into generated `defkeymap.c` by `loadkeys --mktable --unicode`.
- Important content: keymap set declarations, modifier-specific `keycode` mappings, console switching/debug actions, escape-sequence `string` definitions, and many `compose` rules for extended characters.
- Risks/study notes: this is configuration, but it directly affects runtime keyboard behavior. Comments show deliberate tradeoffs around `AltGr` and `Boot` mappings, and the visible replacement characters in compose rules make file encoding/rendering a real maintenance concern.
