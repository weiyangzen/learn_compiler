# Research: sources/bpf-next/drivers/pci/controller/pcie-altera-msi.c

Source group: `group-002950-68bdbbe347b6`
Grouped report: `Docs/researches/groups/group-002950-68bdbbe347b6_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-altera-msi.c`
Altera PCIe MSI support driver that provides an MSI parent domain over a simple 32-vector vector-slave region and CSR status/mask registers. Endpoints target a per-vector MMIO address; reading that address clears the interrupt.

Important symbols/configuration: `struct altera_msi` holds CSR/vector mappings, vector physical base, allocation bitmap, domain, and chained IRQ. `altera_irq_domain_alloc/free()` manages vector ownership and hardware mask bits. `altera_compose_msi_msg()` encodes the message address as `vector_phy + hwirq * 4`, with MSI data equal to the vector number. `altera_msi_isr()` scans `MSI_STATUS`, dummy-reads the vector slot to clear, then dispatches the inner domain IRQ.

Dependencies/integration: uses MSI parent-domain helpers, chained IRQs, DT `num-vectors`, and platform resources named `csr` and `vector_slave`. It is intended to back the Altera PCIe root-port driver or compatible endpoint routing.

Risks: capacity is fixed by DT and capped by `MAX_MSI_VECTORS`; there is no per-vector affinity handling. Clearing relies on dummy reads from vector space, so mapping correctness is critical. Removal tears down masks and chained handler but assumes a single domain instance per device.

Study notes: the MSI model is unusually direct: each vector has its own target address. Read `compose_msi_msg()` and ISR clearing together.
