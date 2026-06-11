# Research: sources/bpf-next/drivers/irqchip/irq-vf610-mscm-ir.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-vf610-mscm-ir.c`
Purpose: Vybrid MSCM interrupt router that transparently routes peripheral IRQs to the current CPU core before forwarding to a parent GIC or NVIC. Important symbols are `struct vf610_mscm_ir_chip_data`, enable/disable methods updating `MSCM_IRSPRC(n)`, PM notifier-based save/restore, and hierarchy domain alloc that emits either 1-cell NVIC or 3-cell GIC parent specs. Dependencies are DT hierarchy, syscon `fsl,cpucfg` to read `MSCM_CPxNUM`, CPU PM notifier APIs, and a parent interrupt controller domain. Integration role: on request, the router writes the caller CPU mask into the routing register for that peripheral interrupt and then enables the parent IRQ. Risks/study notes: the driver uses a global singleton and notifier, so multiple instances are unlikely; enable path warns if an IRQ was already routed to some other CPU mask.
