# Research: sources/bpf-next/arch/mips/sgi-ip27/ip27-nmi.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-nmi.c`
- Purpose: cross-node NMI dump support that captures PROM-saved registers for each CPU and then resets the node.
- Key symbols: `install_cpu_nmi_handler()`, `nmi_cpu_eframe_save()`, `nmi_dump_hub_irq()`, `nmi_node_eframe_save()`, `nmi_eframes_save()`, `nmi_dump()`.
- Dependencies/integration: uses PROM-defined NMI memory areas (`NMI_ADDR`, `IP27_NMI_KREGS_OFFSET`), per-node Hub registers, and a spinlock to serialize the actual dump/reset path.
- Risks/study notes: `for (slice = 0; slice < NODE_NUM_CPUS(slice); slice++)` is worth checking if `NODE_NUM_CPUS` ever stops being a constant macro. The non-`REAL_NMI_SIGNAL` path waits until every online CPU reports in before resetting.
