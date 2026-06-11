# Research: sources/bpf-next/drivers/char/ppdev.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/ppdev.c`
- Purpose: user-space parallel-port driver behind `/dev/parportN`, exposing claim/release, IEEE1284 negotiation, register access, IRQ notification, and streaming read/write.
- Important symbols: per-open `struct pp_struct`; deferred `register_device()` with `parport_register_dev_model`; large `pp_do_ioctl()` implementing the ppdev ABI; `pp_read`/`pp_write` support EPP fast paths and respect current IEEE1284 mode; `pp_irq()` counts interrupts for `poll()`/`PPCLRIRQ`.
- Dependencies/configuration: depends heavily on the parport subsystem, IEEE1284 state machine, and compat ioctls; device nodes are created/destroyed via `pp_attach`/`pp_detach` parport driver hooks.
- Integration role: mediates between VFS callers and `struct pardevice`; per-open objects are lightweight until first `PPCLAIM`, when registration/claiming occurs.
- Risks/study notes: global `pp_do_mutex` serializes all ioctls across all instances, simplifying state transitions but limiting concurrency; release path contains cleanup logic for buggy user space that forgets to negotiate back or release the port.
