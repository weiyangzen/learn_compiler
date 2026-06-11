# Research: sources/bpf-next/drivers/pci/controller/pci-xgene-msi.c

Source group: `group-002950-68bdbbe347b6`
Grouped report: `Docs/researches/groups/group-002950-68bdbbe347b6_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-xgene-msi.c`
Standalone APM X-Gene v1 MSI controller driver that exposes a PCI MSI parent domain over a banked MSI termination block. It partitions MSI frames across CPUs so affinity changes only require recomposing MSI messages, not atomically changing both address and data.

Important symbols/configuration: `struct xgene_msi` stores MMIO base, target address, bitmap allocator, GIC IRQs, and inner MSI domain. `compute_hwirq()` encodes frame/index/data into a reduced logical vector space. `xgene_compose_msi_msg()` maps effective affinity to frame address. `xgene_msi_isr()` walks frame-level pending bits (`MSIINTn`) and per-index pending bits (`MSInIRx`) to dispatch domain IRQs.

Dependencies/integration: relies on chained GIC IRQs, MSI parent-domain helpers (`msi_create_parent_irq_domain`), DT matching, CPU affinity APIs, and the separate X-Gene PCIe host driver expecting this domain to exist.

Risks: vector capacity is intentionally reduced from raw hardware capability to make migration safe; there is a single global controller pointer (`xgene_msi_ctrl`), so multi-instance support is not apparent. IRQ affinity is statically assigned per frame/GIC IRQ and marked `IRQ_NO_BALANCING`, which is a policy choice tied to the hardware model.

Study notes: the important conceptual piece is the frame-to-CPU partitioning described in comments. Read `compute_hwirq()` and `xgene_compose_msi_msg()` together.
