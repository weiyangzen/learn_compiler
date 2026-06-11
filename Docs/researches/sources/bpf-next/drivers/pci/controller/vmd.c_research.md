# Research: sources/bpf-next/drivers/pci/controller/vmd.c

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/controller/vmd.c`
- Purpose: Intel VMD host-bridge virtualization driver. It exposes devices behind a VMD controller as a separate synthetic PCI domain and optionally remaps their MSI/MSI-X through a VMD-managed IRQ domain.
- Important symbols: `struct vmd_dev` is the synthetic host controller; `struct vmd_irq_list` and `struct vmd_irq` implement demultiplexing from one VMD MSI-X vector to multiple child-device IRQs; `vmd_enable_domain()` builds resources, IRQ remapping, root bus, reset, scan, and power-management quirks.
- MSI design: child devices in the VMD domain allocate IRQs from `vmd_msi_domain_ops`; `vmd_compose_msi_msg()` points at the VMD MSI-X table destination ID; runtime enable/disable uses RCU/SRCU-protected linked lists per VMD vector.
- Dependencies/integration: tightly coupled to x86 MSI message format, PCI host bridge internals, ACPI companion lookup hooks, and VMD vendor capability/register layout. Features are selected per PCI ID via `vmd_ids[]`.
- Risks: concurrency is nontrivial, combining global raw spinlock, per-vector SRCU, managed IRQ lifecycles, and suspend/resume re-requesting; guest/Xen and shadow-register paths materially change MSI-remapping behavior and address offsets; `vmd_domain_reset()` directly rewrites downstream bridge windows and assumes ECAM contents are accessible and sane.
- Study notes: the key conceptual split is between “VMD as a fake root complex” and “VMD as an MSI remapper/multiplexer.” Follow `vmd_probe()` → `vmd_enable_domain()` → `vmd_create_irq_domain()` to understand domain setup.
