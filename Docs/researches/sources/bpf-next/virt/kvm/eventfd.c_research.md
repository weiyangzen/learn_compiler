# Research: sources/bpf-next/virt/kvm/eventfd.c

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/virt/kvm/eventfd.c`
Large implementation of both `irqfd` and `ioeventfd` support for KVM. On the IRQ side, important flows are `irqfd_wakeup()`, `irqfd_inject()`, resampler management, assignment/deassignment, routing updates, and VM teardown; on the I/O side, `_ioeventfd`, `ioeventfd_write()`, and `kvm_assign/deassign_ioeventfd*()` translate MMIO/PIO writes into eventfd signals. Study note: this file is heavily about lifetime and locking discipline across eventfd waitqueues, SRCU, KVM routing, and workqueues.
