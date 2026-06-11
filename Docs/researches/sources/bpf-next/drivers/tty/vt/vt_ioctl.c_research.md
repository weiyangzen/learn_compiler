# Research: sources/bpf-next/drivers/tty/vt/vt_ioctl.c

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/tty/vt/vt_ioctl.c`
- Purpose: central VT/KD ioctl implementation for Linux virtual consoles, covering keyboard/display ioctls, VT lifecycle, process-controlled VT switching, wait/event APIs, resize/deallocate paths, compat handling, and suspend-driven console moves.
- Important symbols: `vt_ioctl()` is the top-level dispatcher; `vt_k_ioctl()` handles KD/KDSETMODE/keyboard/font/sound ioctls; `vt_io_ioctl()` handles screen map/unimap/color map ioctls; `change_console()` and `complete_change_console()` implement front/back halves of VT switching; `vt_event_post()` / `vt_event_wait_ioctl()` implement `VT_WAITEVENT`; `vt_compat_ioctl()` adapts 32-bit userspace layouts.
- Dependencies: tightly coupled to `struct vc_data`, `vc_cons[]`, `fg_console`, tty ownership/capability checks, `console_lock`, keyboard helpers (`vt_do_*`), selection state, waitqueues/spinlocks for event delivery, and PM helpers for suspend console migration.
- Integration role: this is the VT user ABI boundary. It translates user-visible console numbering (1..N, with 0 meaning current in some paths) to kernel indices (0..N-1), mediates permission checks, and coordinates with console switching, tty lifetime, and process-controlled VTs.
- Risks: many user-copy paths and ABI-specific semantics; mixed locking styles (`guard`, `scoped_guard`, raw `console_lock()`); several FIXME comments around tty/refcount/locking; resize/deallocate loops touch global console state; compat pointer reinterpretation in `compat_kdfontop_ioctl()` / `compat_unimap_ioctl()` is easy to break; switch behavior depends on process liveness and graphics/text mode interactions.
