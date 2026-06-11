# Research: sources/bpf-next/drivers/tty/hvc/hvc_console.h

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/hvc/hvc_console.h`
- Purpose: shared HVC core/backend contract.
- Important symbols/configuration: `MAX_NR_HVC_CONSOLES` limits early-console slots to 16; `HVC_ALLOC_TTY_ADAPTERS` reserves 8 tty adapters for the generic driver; `struct hvc_struct` embeds `tty_port`, output buffer state, resize work, backend pointer, and list links.
- Dependencies: imports tty/spinlock types; `struct hv_ops` defines the backend ABI (`get_chars`, `put_chars`, `flush`, notifier hooks, modem-control hooks, `dtr_rts`).
- Integration role: exposes `hvc_instantiate()`, `hvc_alloc()`, `hvc_remove()`, `hvc_poll()`, `hvc_kick()`, and resize helpers used by every backend in this subset.
- Risks and study notes: backend authors must obey locking comments, especially around `__hvc_resize()` and notifier callbacks; console-slot count and tty-allocation count are compile-time limits; `cpus_are_in_xmon()` is stubbed out unless `CONFIG_XMON && CONFIG_SMP`.
