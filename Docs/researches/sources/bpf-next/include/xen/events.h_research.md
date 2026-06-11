# Research: sources/bpf-next/include/xen/events.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/events.h`
Primary Linux-side Xen event-channel API, declaring bind/unbind helpers for evtchn/virq/ipi/pirq/MSI, late-EOI support, polling, priority control, remote notification, resume/init, and debug entry points. Dependencies include IRQ, MSI, arch Xen hypercalls/events, and xenbus; risks are high because this is concurrency/interrupt critical, mixes Linux IRQ numbers with Xen ports, and exposes multiple lifetime-sensitive binding styles.
