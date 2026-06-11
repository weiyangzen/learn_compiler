# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/affinity.c

Source group: `group-001979-522fd320dae1`
Grouped report: `Docs/researches/groups/group-001979-522fd320dae1_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/affinity.c`
Purpose: NUMA- and CPU-topology-aware affinity management for HFI1 interrupts, completion vectors, and user process placement.

Important symbols/configuration:
- Global state: `node_affinity` (`struct hfi1_affinity_node_list`) and per-node device counter `hfi1_per_node_cntr`.
- CPU-set bookkeeping: `init_cpu_mask_set()`, `cpu_mask_set_get_first()`, `cpu_mask_set_put()`, and generation rollover helpers `_cpu_mask_set_gen_inc/_dec`.
- NUMA/node setup: `node_affinity_init()`, `hfi1_dev_affinity_init()`, `hfi1_dev_affinity_clean_up()`, `node_affinity_destroy_all()`.
- Completion-vector mapping: `_dev_comp_vect_cpu_mask_init()`, `_dev_comp_vect_mappings_create()`, `hfi1_comp_vectors_set_up()`, `hfi1_comp_vect_mappings_lookup()`.
- IRQ placement and runtime updates: `get_irq_affinity()`, `hfi1_get_irq_affinity()`, `hfi1_put_irq_affinity()`, SDMA notifier callbacks `hfi1_irq_notifier_notify()` / `hfi1_update_sdma_affinity()`.
- Process placement: `hfi1_get_proc_affinity()` prefers local NUMA, then non-IRQ CPUs, then IRQ CPUs, while filling real cores before HT siblings.

Dependencies:
- Linux topology and affinity APIs: `cpumask_*`, `topology_sibling_cpumask()`, `cpumask_of_node()`, `irq_set_affinity_hint()`, `irq_set_affinity_notifier()`.
- Driver-local types from `hfi.h`, `sdma.h`, and tracing/debug macros from `trace.h`.

Integration role:
- Central policy engine for how HFI1 spreads work across CPUs. It influences interrupt latency, SDMA behavior, completion handling, and user context placement.
- The code maintains both global per-node policy and per-device allocations, so it sits between topology discovery and runtime IRQ/context setup.

Risks:
- Global mutable state with shared masks and generation counters is synchronization-sensitive; most correctness depends on `node_affinity.lock` and careful `used` mask maintenance.
- Several algorithms assume stable topology properties, especially HT sibling layout and NUMA-node reporting from PCI/firmware.
- Error paths are nontrivial: partial completion-vector allocations and notifier setup/cleanup need to stay balanced.
- `hfi1_update_sdma_affinity()` mutates both IRQ hints and shared node masks based on `/proc/irq` user changes; stale accounting would skew later allocations.

Study notes:
- Start with the three resource classes separately: IRQ affinity, completion vectors, and process affinity. They reuse similar mask machinery but have different policies.
- The “generation” concept is important: once all CPUs in a set are used, the allocator wraps and starts over while preserving rotation behavior.
- `init_real_cpu_mask()` is a key policy decision: the driver tries physical cores first and only later uses sibling HT threads.
