# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/affinity.h

Source group: `group-001979-522fd320dae1`
Grouped report: `Docs/researches/groups/group-001979-522fd320dae1_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/affinity.h`
Purpose: declarations and core data structures for HFI1 affinity management.

Important symbols/configuration:
- `enum irq_type` classifies MSI-X consumers: `IRQ_SDMA`, `IRQ_RCVCTXT`, `IRQ_NETDEVCTXT`, `IRQ_GENERAL`, `IRQ_OTHER`.
- `struct cpu_mask_set` pairs a candidate mask, a `used` mask, and a generation counter for round-robin allocation.
- `struct hfi1_affinity_node` stores per-NUMA-node state: default interrupt CPUs, receive interrupt CPUs, general interrupt CPUs, completion-vector CPUs, and per-CPU completion-vector load counters.
- `struct hfi1_affinity_node_list` is the global container with `real_cpu_mask`, process-allocation state, topology summary, and a mutex.

Dependencies:
- Includes `hfi.h`; the APIs take `struct hfi1_devdata`, `struct hfi1_msix_entry`, and `struct rvt_dev_info`.

Integration role:
- Establishes the ABI between `affinity.c` and the rest of the HFI1 driver. Callers only see high-level operations like `hfi1_get_irq_affinity()` or `hfi1_get_proc_affinity()`.

Risks:
- The structures expose enough mutable state that misuse outside `affinity.c` could break allocator invariants, though the header mostly funnels callers toward functions.
- `struct cpumask` members are embedded directly, so object size and stack/heap placement assumptions matter.

Study notes:
- Read this before `affinity.c` to understand which masks are global vs per-node vs per-device.
- The header reveals the intended abstraction boundaries more clearly than the implementation.
