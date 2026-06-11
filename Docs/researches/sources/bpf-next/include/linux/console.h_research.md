# Research: sources/bpf-next/include/linux/console.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/console.h`
Purpose: major console/printk/VT framework header covering console drivers, VT switch callbacks, legacy console registration, and newer nbcon state/callbacks.

- Important symbols: `struct consw` for VT rendering backends, `struct console` for printk console drivers, console flag enums, nbcon types (`nbcon_state`, `nbcon_context`, `nbcon_write_context`, `enum nbcon_prio`), console iteration helpers, registration/locking APIs, `console_is_usable()`.
- Configuration: branches on `CONFIG_VGA_CONSOLE`, `CONFIG_VT`, `CONFIG_LOCKDEP`, `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_PRINTK`, `CONFIG_TTY`.
- Dependencies: atomic/SRCU/RCU wait/IRQ work/SMP infrastructure, VT types, tty, device/braille/printk internals.
- Integration role: this is the shared API boundary for console backends, printk core, and VT code.
- Risks: mixed legacy and nbcon models increase complexity. Some helpers require `console_srcu_read_lock()` or `console_list_lock()` invariants; violating them gives stale state or use-after-unregister bugs. The `write_atomic`/unsafe takeover semantics are subtle.
- Study notes: there are really two frameworks here: `consw` for virtual terminal display hardware and `console` for printk output devices. They intersect but are not the same abstraction.
