# Research: sources/bpf-next/drivers/xen/evtchn.c

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/evtchn.c`
Purpose: `/dev/xen/evtchn` userspace interface for binding event channels, receiving notifications through a ring, re-enabling late-EOI channels, and issuing control ioctls.

Important symbols/configuration:
- `struct per_user_data` owns one file descriptor’s rb-tree of bound ports, notification ring, wake queues, async signaling state, and optional domain restriction.
- `struct user_evtchn` tracks one userspace-bound port plus enable/unbind state.
- `evtchn_interrupt()` disables the logical port until userspace writes it back for re-enable, then queues the port number into the ring.
- Ioctls cover bind/unbind/static bind/notify/reset/restrict-domid operations.

Dependencies:
- Uses exported event APIs from the event core: `bind_evtchn_to_irqhandler_lateeoi`, `evtchn_make_refcounted`, `irq_from_evtchn`, `xen_irq_lateeoi`, `unbind_from_irqhandler`.
- Hypercalls directly create channels (`EVTCHNOP_bind_virq`, `bind_interdomain`, `alloc_unbound`).
- Linux miscdevice, poll/fasync, rb-tree, and waitqueue infrastructure.

Integration role:
- Kernel-to-userspace event demux path for tools and daemons that need raw event-channel access instead of in-kernel drivers.
- Late-EOI mode is used so userspace explicitly re-arms delivery by writing ports back.

Risks:
- Ring overflow sets a sticky error and stops normal reads until reset.
- `enabled`/`unbinding` are manipulated across IRQ and userspace contexts; correctness depends on `bind_mutex` and ring locks.
- `restrict_domid` is a security control; any bypass would expose cross-domain channel creation.

Study notes:
- The user-visible protocol is simple: bind via ioctl, `read()` port numbers, `write()` those ports back to re-enable.
- The rb-tree only indexes by port; file offset/ring state are separate concerns.
