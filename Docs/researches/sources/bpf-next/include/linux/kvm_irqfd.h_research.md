# Research: sources/bpf-next/include/linux/kvm_irqfd.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/kvm_irqfd.h`
Declares internal irqfd/resampler objects used to inject eventfd-triggered interrupts into guests. Key types are `struct kvm_kernel_irqfd_resampler` for shared level-trigger deassert/resample tracking and `struct kvm_kernel_irqfd` for eventfd wait state, routing entry fast path, work items, irq bypass, and optional vCPU association.

It depends on `kvm_host.h`, poll/eventfd/workqueue/irq bypass infrastructure, and plugs into KVM IRQ routing/ack notifier paths. Risk areas are RCU/list lifetime and split locking (`irqfds.lock`, `resampler_lock`, `seqcount_spinlock_t irq_entry_sc`) because fast injection paths read routing while teardown and resampler sharing mutate it concurrently.
