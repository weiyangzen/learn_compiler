# Research: sources/bpf-next/drivers/hv/mshv_eventfd.h

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_eventfd.h`
Purpose: internal declarations for `irqfd`/`ioeventfd` state and APIs.

Important symbols/configuration: `struct mshv_irqfd_resampler` groups irqfds sharing a GSI/resample notifier; `struct mshv_irqfd` stores eventfd contexts, cached guest-routing info, waitqueue/poll hooks, shutdown work, and optional resampler linkage; `struct mshv_ioeventfd` stores address/length/datamatch/doorbell binding. Public helpers initialize/release eventfd state, register/unregister ack notifiers, update irqfd/ioeventfd mappings, and manage the cleanup workqueue.

Dependencies/integration: includes `mshv_root.h` for partition, irq notifier, routing, and user-ABI structures.

Risks: field naming reflects tight coupling to locking rules not restated here; correct use requires following implementation constraints, especially around `seqcount_spinlock_t`, RCU hlist membership, and eventfd lifetime.

Study notes: this header is the bridge between partition core and the eventfd implementation; the actual policy lives in `mshv_eventfd.c`.
