# Research: sources/bpf-next/drivers/tty/hvc/hvc_iucv.c

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/hvc/hvc_iucv.c`
- Purpose: z/VM IUCV-backed HVC implementation with multi-line tty devices, connection filtering, sysfs state, and message-based transport.
- Important symbols/configuration: message types `MSG_TYPE_*`, states `IUCV_DISCONN`/`CONNECTED`/`SEVERED` and `TTY_CLOSED`/`OPENED`, `struct hvc_iucv_private`, mempool-backed `struct iucv_tty_buffer`, filter limits `MAX_VMID_FILTER`, module parameter plumbing for `hvc_iucv_allow`.
- Dependencies: IUCV subsystem (`iucv_register`, path/message callbacks, device allocation), EBCDIC helpers, workqueues, wait queues, HVC core resize/hangup/notifier hooks.
- Integration role: registers console slot 0 early with `hvc_instantiate()`, allocates per-line HVC devices with `hvc_alloc()`, maps IUCV message traffic into HVC `get_chars`/`put_chars`, and exposes per-device `termid`/`state`/`peer` attributes.
- Risks and study notes: lock ordering is subtle (`priv->lock` vs IUCV/path operations); sever/hangup is intentionally two-phase and special-cases console sessions; message receive is lazy and can return `-EPIPE` to force tty hangup; filter parsing may be deferred until slab is available.
