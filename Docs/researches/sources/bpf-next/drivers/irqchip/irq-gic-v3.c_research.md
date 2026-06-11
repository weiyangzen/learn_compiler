# Research: sources/bpf-next/drivers/irqchip/irq-gic-v3.c

Source group: `group-002058-7f1992ad4d19`
Grouped report: `Docs/researches/groups/group-002058-7f1992ad4d19_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-v3.c`
Purpose: primary GICv3/v4 interrupt controller driver handling distributor/redistributor init, IRQ domain translation/allocation, CPU interface programming, SGIs/IPIs, affinity, pseudo-NMI priority handling, OF/ACPI discovery, and optional handoff to MBI/ITS layers.

Important symbols/configuration:
- Global controller state: `struct gic_chip_data gic_data`, `struct redist_region`, per-CPU redistributor pointers via `gic_data.rdists.rdist`.
- Priority/security model: `dist_prio_irq`, `dist_prio_nmi`, `gic_prio_init()`, `gic_has_group0()`, `gic_dist_security_disabled()`, `supports_pseudo_nmis`.
- IRQ chips: `gic_chip` and `gic_eoimode1_chip`; split-EOI mode is gated by `supports_deactivate_key`.
- Domain and translation: `gic_irq_domain_ops`, `gic_irq_domain_translate()`, `gic_irq_domain_map()`, PPI partition affinity via `gic_irq_get_fwspec_info()`.
- Redistributor discovery/features: `gic_populate_rdist()`, `gic_update_rdist_properties()`, `has_vlpis`, `has_rvpeid`, `has_direct_lpi`, `ppi_nr`.
- Optional subsystems: `mbi_init()`, `its_init()`, `its_cpu_init()`, `its_lpi_memreserve_init()`, fallback `gicv2m_init()` when LPIs are unavailable.

Dependencies/integration:
- Consumes architecture sysregs/MMIO helpers from `arm-gic-v3.h` and common helpers from `arm-gic-common.h`.
- Exposes the base wired IRQ domain used by both the ITS and MBI child domains.
- Firmware integration is split between DT (`gic_of_init`) and ACPI MADT parsing (`gic_acpi_init`), with KVM metadata export when virtualization is supported.

Risks:
- Security/pseudo-NMI behavior depends on interaction between distributor `DS` state and `SCR_EL3.FIQ`; wrong assumptions here break masking and NMI semantics.
- Many errata/quirk paths alter basic behavior: redistributor wake, ESPI visibility, affinity encoding, alias distributor windows, deactivate behavior.
- Mixed support for SPIs/ESPIs/PPIs/EPPIs/LPIs means register offset conversion (`convert_offset_index()`) is central and error-prone.
- CPU hotplug safety depends on redistributor discovery succeeding early; ACPI can explicitly blacklist CPUs with inaccessible redistributors.

Study notes:
- This is the root of the stack: understand `gic_init_bases()` first, then IRQ domain mapping, then per-CPU init/SGI send path.
- The visible code shows the contract between base GIC and ITS clearly: LPIs only map if `gic_dist_supports_lpis()`, and redistributor feature probing drives what the ITS layer can expose.
