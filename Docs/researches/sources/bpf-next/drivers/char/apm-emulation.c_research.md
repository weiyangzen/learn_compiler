# Research: sources/bpf-next/drivers/char/apm-emulation.c

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/apm-emulation.c`
- Purpose: userspace-visible APM emulation layer for systems without BIOS APM, built on Linux PM suspend/hibernate notifications.
- Important symbols: per-open state `struct apm_user` and `enum apm_suspend_state`; queue helpers; device ops `apm_read()`, `apm_poll()`, `apm_ioctl()`; kernel worker thread `kapmd`; PM notifier `apm_suspend_notifier()`; exported hook `apm_queue_event()`.
- Dependencies: miscdevice `/dev/apm_bios`, optional `/proc/apm`, PM notifier chain, freezer-aware waiting, and optional platform callback `apm_get_power_status`.
- Integration role: translates kernel PM events into old APM event semantics and coordinates userspace acknowledgements before suspend.
- Risks: suspend handshake is stateful and timing-sensitive; shared global queues plus per-user queues require careful state transitions; `wait_event_interruptible()` in `apm_read()` ignores negative wakeup return and then continues, which is subtle; one global worker serializes all queued APM events.
- Study notes: the most important logic is the suspend ACK state machine from `SUSPEND_PENDING` through `SUSPEND_ACKED/DONE`; read that together with `apm_suspend_notifier()`.
