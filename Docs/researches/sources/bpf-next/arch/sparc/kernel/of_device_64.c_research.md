# Research: sources/bpf-next/arch/sparc/kernel/of_device_64.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/of_device_64.c`
Purpose: 64-bit SPARC OF device enumerator plus OF interrupt-map / PCI swizzle handling and simple `of_ioremap()` resource reservation wrappers. Important symbols are `of_ioremap()`, the 64-bit bus translator table including `simba` and `fhc`, `build_one_device_irq()`, `apply_interrupt_map()`, `pci_irq_swizzle()`, and the same `scan_*` device registration flow. Dependencies are OF interrupt translators (`irq_trans`), PCI-specific OF conventions, NUMA node affinity setting for IRQs, and common helpers in `of_device_common.*`. Integration role: creates platform devices with translated MMIO/IRQ data for sparc64 firmware trees, including quirky PCI bridge interrupt routing. Risks/study notes: many fallback paths preserve original IRQ values when translation cannot be completed, and resource translation masks hypervisor high bits when `tlb_type == hypervisor`.
