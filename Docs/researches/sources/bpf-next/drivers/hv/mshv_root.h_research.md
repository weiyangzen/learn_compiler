# Research: sources/bpf-next/drivers/hv/mshv_root.h

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_root.h`
Purpose: core internal header for the `mshv_root` module, defining partition/VP/region/IRQ/doorbell state and all major internal interfaces.

Important symbols/configuration: Hyper-V version guardrails `MSHV_HV_MIN_VERSION`/`MAX_VERSION`; `MSHV_MAX_VPS` and partition hash size; `struct mshv_vp` contains mapped Hyper-V state pages, stats pages, and run-state flags for scheduler interaction; `struct mshv_partition` owns memory regions, VP array, IRQ routing/SRCU state, eventfd lists, async hypercall completion state, and debugfs dentries; `struct mshv_mem_region` is refcounted and can be pinned, movable, or MMIO.

Dependencies/integration: includes uapi `linux/mshv.h`, mmu-notifier support, and trace headers. It declares the full set of Hyper-V hypercall wrappers, SynIC functions, port-table APIs, stats mapping, region helpers, and debugfs hooks consumed across the driver.

Risks: this header exposes many shared invariants only implicitly: partition lifetime is refcount+RCU based, routing mixes mutex/SRCU/spinlock domains, and some comments document important ABI constraints such as “one async hypercall in flight per partition.”

Study notes: use this as the structural map for the whole subsystem; the data layout here explains most cross-file interactions.
