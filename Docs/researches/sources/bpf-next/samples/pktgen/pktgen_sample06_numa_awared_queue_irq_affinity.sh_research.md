# Research: sources/bpf-next/samples/pktgen/pktgen_sample06_numa_awared_queue_irq_affinity.sh

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/pktgen/pktgen_sample06_numa_awared_queue_irq_affinity.sh`
- Purpose / key symbols: NUMA-aware multiqueue pktgen sample that discovers interface NUMA node, IRQs, and CPUs via helper functions, binds IRQ affinity through `/proc/irq/*/smp_affinity_list`, pins pktgen threads to those CPUs, and locks queue selection with `queue_map_min/max`.
- Dependencies / integration / risks / study notes: tightly depends on helper functions `get_iface_node`, `get_iface_irqs`, and `get_node_cpus` plus writable procfs IRQ affinity controls; integration role is stronger than other pktgen samples because it coordinates NIC IRQ routing, queue choice, and pktgen CPU selection together; risks are operational and privileged: it mutates system IRQ affinity and assumes the returned IRQ/CPU arrays line up with the desired queue topology.
