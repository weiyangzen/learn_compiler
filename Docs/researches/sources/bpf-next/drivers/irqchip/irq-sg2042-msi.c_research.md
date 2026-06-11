# Research: sources/bpf-next/drivers/irqchip/irq-sg2042-msi.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-sg2042-msi.c`
Purpose: MSI middle-layer irqchip for Sophgo SG2042/SG2044, bridging platform resources and a parent interrupt domain. Key symbols are `sg204x_msi_chipdata` for register/range state, the SG2042 vs SG2044 `irq_chip` implementations (`*_irq_ack`, `*_compose_msi_msg`), bitmap-backed allocation (`sg204x_msi_allocate_hwirq`/`free_hwirq`), and `msi_parent_ops` feature flags that differ by SoC generation. Dependencies are Linux MSI/domain helpers (`msi_create_parent_irq_domain`, `irq_domain_alloc_irqs_parent`, `msi_lib_init_dev_msi_info`) plus firmware properties like `msi-ranges` and named MMIO რეს. Integration role: probe parses vector base/count/type, finds the parent PLIC domain, allocates a middle MSI domain, and programs outbound MSI address/data format per chip. Risks/study notes: allocation is region-order based so non-power-of-two requests matter; SG2042 uses bitmask payloads while SG2044 uses per-32-vector doorbells; error unwinding frees bitmap regions and parent IRQs but depends on `msi-ranges` shape being exactly what the parser expects.
