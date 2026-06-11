# Research: sources/bpf-next/drivers/tty/hvc/hvc_console.c

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/hvc/hvc_console.c`
- Purpose: core HVC tty/console driver that bridges Linux `console`/`tty` APIs to backend-specific `hv_ops` implementations.
- Important symbols/configuration: `struct console hvc_console`, global `hvc_driver`, `hvc_task`, `hvc_structs` list, early-console tables `cons_ops[]`/`vtermnos[]`, polling thread `khvcd`, buffer sizes `N_OUTBUF`/`N_INBUF`, backoff `timeout` with `MIN_TIMEOUT`/`MAX_TIMEOUT`.
- Dependencies: relies on `struct hvc_struct`/`struct hv_ops` from `hvc_console.h`, tty core (`tty_port_*`, flip buffer, hangup, modem control), and backend `get_chars`/`put_chars`/`flush`/notifier hooks.
- Integration role: `hvc_instantiate()` registers early console slots, `hvc_alloc()` attaches hotplug/runtime backends, `__hvc_poll()` multiplexes backend I/O, and tty ops expose open/close/write/throttle/modem-control behavior to userspace.
- Risks and study notes: concurrency is central (`hvc_structs_mutex`, `hp->lock`, port lock, workqueue resize); `hvc_write()` contains an explicit `FIXME` around an unprotected `port.count` check; lazy init via `hvc_needs_init` is one-shot and appears non-retrying on failure; hangup/close/remove paths depend on correct `tty_port` refcounting and notifier semantics.
