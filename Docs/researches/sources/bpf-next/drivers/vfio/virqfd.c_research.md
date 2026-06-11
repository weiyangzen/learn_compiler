# Research: sources/bpf-next/drivers/vfio/virqfd.c

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/virqfd.c`
Purpose: generic eventfd-to-callback adapter used by VFIO IRQ code. Important symbols are `vfio_virqfd_enable()`, `vfio_virqfd_disable()`, `vfio_virqfd_flush_thread()`, the `virqfd_wakeup()` poll callback, and the single-thread cleanup workqueue. Integration role: bus-specific VFIO drivers use this to wire eventfds into mask/unmask/trigger behavior without duplicating eventfd polling logic. Study note: lifetime safety depends on `virqfd_lock`, `*pvirqfd` pointer clearing, and deferred shutdown through the cleanup workqueue.
