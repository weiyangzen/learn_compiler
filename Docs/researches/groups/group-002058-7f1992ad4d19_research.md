## `sources/bpf-next/drivers/irqchip/irq-gic-v3-its.c`
Purpose: main GICv3 ITS driver for LPIs/MSI, extended here to cover GICv4/v4.1 virtual LPIs, vPE doorbells, SGI virtualization, ITS table allocation, redistributor LPI table setup, probe/reset, and suspend/resume. It owns the ITS command queue protocol and most of the lifetime rules for `its_node`, `its_device`, `its_vpe`, and LPI ranges.

Important symbols/configuration:
- Core state: `struct its_node`, `struct its_device`, `struct its_collection`, `struct its_baser`, `struct event_lpi_map`.
- Command path: `struct its_cmd_desc`, `struct its_cmd_block`, `its_build_*_cmd()`, `its_send_single_command()`, `its_send_single_vcommand()`.
- LPI memory/layout: `lpi_id_bits`, `LPI_PROPBASE_SZ`, `LPI_PENDBASE_SZ`, `its_setup_lpi_prop_table()`, `allocate_lpi_tables()`, LPI free-list allocator via `lpi_range_list`.
- IRQ chips/domains: `its_irq_chip`, `its_vpe_irq_chip`, `its_vpe_4_1_irq_chip`, `its_sgi_irq_chip`, plus `its_domain_ops`, `its_vpe_domain_ops`, `its_sgi_domain_ops`.
- Virtualization pivots: `is_v4()`, `is_v4_1()`, `its_vlpi_map/unmap`, `its_send_vmapp/vmovp/vmapti`, `gic_requires_eager_mapping()`, `vpe_proxy` fallback for non-DirectLPI systems.
- Quirk/config flags: `ITS_FLAGS_*`, `gfp_flags_quirk`, `its_quirks[]`; many paths change cacheability/shareability, table sizes, affinity constraints, and MSI base composition.

Dependencies/integration:
- Tightly coupled to redistributor state in `struct rdists *gic_rdists` from `irq-gic-v3.c`; uses GIC register helpers/macros from `arm-gic-v3.h`/`arm-gic-v4.h`.
- Exposes MSI parent domains via `msi_create_parent_irq_domain()` and relies on `irq-msi-lib`, IOMMU MSI preparation, OF/ACPI/IORT discovery, EFI memory reservation, CPU hotplug, and syscore suspend hooks.
- Integrates with `irq-gic-v4.c` through `its_init_v4()` and the `irq_set_vcpu_affinity()` command multiplexing model.

Risks:
- Concurrency is intricate: mixed `raw_spinlock`, mutex, per-vPE locks, VM-level `vmapp_lock`, and command queue serialization; `VMOVP` ordering is explicitly global and fragile.
- Memory coherency handling is architecture/quirk dependent; many correctness paths hinge on choosing flush vs barriers correctly for PROPBASE/PENDBASE/BASER/command queue.
- Error handling is intentionally lossy in places: leaked pages on encryption/decryption failures, warnings instead of hard failure for some reserved/preallocated table mismatches, and shared ITS/vPE table reuse across siblings.
- Virtual IRQ state changes overload `irq_set_vcpu_affinity()` with a private command ABI; misuse outside this driver family would be easy.

Study notes:
- Read in layers: table allocation/probe, command encoding, physical LPI IRQ chip, VLPI/vPE flows, then firmware discovery/quirks.
- The biggest architectural idea is that host LPIs and guest VLPIs reuse the same DevID/EventID but are mutually mapped, with command emission abstracted behind normal irqchip operations.
- GICv4.1 paths are materially different from GICv4.0: direct invalidation, VSGI support, resident vPE table inheritance, and less dependence on proxy mappings.

## `sources/bpf-next/drivers/irqchip/irq-gic-v3-mbi.c`
Purpose: adds MBI support on top of GICv3 by carving out SPI ranges that can be driven like MSI/MBI doorbells through `GICD_SETSPI_NSR` and optionally `GICD_CLRSPI_NSR`.

Important symbols/configuration:
- Range model: `struct mbi_range { spi_start, nr_spis, bm }`, global `mbi_ranges`, `mbi_range_nr`, `mbi_phys_base`.
- Domain logic: `mbi_domain_ops`, `mbi_irq_domain_alloc/free()`, `mbi_irq_gic_domain_alloc()`.
- Message composition: `mbi_compose_msi_msg()` for standard MSI semantics, `mbi_compose_mbi_msg()` for level-capable MBI using both SETSPI and CLRSPI frames.
- Parent MSI policy: `gic_v3_mbi_msi_parent_ops` changes chip ops depending on `bus_token`.

Dependencies/integration:
- Sits hierarchically above the parent GIC domain from `irq-gic-v3.c`.
- OF-only discovery: requires `msi-controller`, parses `mbi-ranges`, and optionally `mbi-alias` to locate the frame.
- Uses IOMMU MSI setup and `irq-msi-lib` helpers to adapt PCI MSI/MSI-X and platform MSI users.

Risks:
- ACPI is explicitly unsupported; callers reaching this path through non-OF fwnodes get `-EINVAL`.
- Range allocation is bitmap-based and region-local; partial failure handling depends on correct rollback with `mbi_free_msi()`.
- `DOMAIN_BUS_DEVICE_MSI` gains level semantics by overriding chip flags and composing two messages; integration bugs here would show up as stuck level interrupts.

Study notes:
- This file is much narrower than ITS: it does not allocate LPIs, only reserves SPI windows and wraps them in MSI-domain plumbing.
- The key distinction is PCI MSI/MSI-X gets only SETSPI, while generic device MSI gets SETSPI+CLRSPI and level capability.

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

## `sources/bpf-next/drivers/irqchip/irq-gic-v4.c`
Purpose: thin GICv4/v4.1 virtualization shim that exposes vPE/vLPI operations through generic Linux IRQ abstractions instead of directly exporting ITS internals to the hypervisor.

Important symbols/configuration:
- Global hooks: `gic_domain`, `vpe_domain_ops`, `sgi_domain_ops`.
- Capability checks: `gic_cpuif_has_vsgi()`, `has_v4_1()`, `has_v4_1_sgi()`.
- VM/vPE allocation: `its_alloc_vcpu_irqs()`, `its_alloc_vcpu_sgis()`, `its_free_vcpu_irqs()`.
- Runtime control plane: `its_make_vpe_resident()`, `its_make_vpe_non_resident()`, `its_commit_vpe()`, `its_invall_vpe()`, `its_map_vlpi()`, `its_unmap_vlpi()`, `its_prop_update_vlpi()`, `its_prop_update_vsgi()`.
- Initialization handoff: `its_init_v4()` stores domain ops supplied by the ITS driver.

Dependencies/integration:
- Depends on IRQ domains/chips created by `irq-gic-v3-its.c`; almost every operation becomes `irq_set_vcpu_affinity()` with a driver-private `its_cmd_info`.
- Uses `current`/`task_pid_nr()` only to generate unique fwnodes for per-vPE SGI domains.

Risks:
- This file is intentionally an API multiplexing layer; semantic overloading of `irq_set_vcpu_affinity()` is powerful but opaque.
- Error paths mostly collapse to `-ENOMEM`/warns, so debugging often requires understanding the downstream ITS implementation.
- v4.1 SGI allocation is conditional on both hardware capability and installed `sgi_domain_ops`; partial v4.1 support can exist without VSGI.

Study notes:
- The top comment is accurate: this file mostly defines the software contract between KVM-like callers and the ITS irqchip backend.
- Read it as an ABI adapter, not as the place where interrupts are actually programmed.

## `sources/bpf-next/drivers/irqchip/irq-gic-v5-irs.c`
Purpose: initializes and manages the GICv5 IRS block, especially its IST tables for LPIs, CPU IAFFID association, IRS-backed SPI configuration, and IRS/ITS discovery for newer GICv5 systems.

Important symbols/configuration:
- Core state: `struct gicv5_irs_chip_data`, per-CPU `per_cpu_irs_data`, global `irs_nodes`.
- IST setup paths: `gicv5_irs_init_ist()`, `gicv5_irs_init_ist_linear()`, `gicv5_irs_init_ist_two_level()`, on-demand `gicv5_irs_iste_alloc()`.
- Topology/CPU binding: `cpu_iaffid`, `gicv5_irs_cpu_to_iaffid()`, `gicv5_irs_register_cpu()`, DT `cpus` + `arm,iaffids`, ACPI `irs_id` + `iaffid`.
- SPI/PE ops: `gicv5_spi_irq_set_type()`, `gicv5_irs_wait_for_spi_op()`, `gicv5_irs_wait_for_pe_selr()/cr0()`.
- Memory/cache policy: `IRS_FLAGS_NON_COHERENT`, `gicv5_irs_init_bases()` programs `IRS_CR1` cache/shareability fields differently for coherent vs non-coherent systems.

Dependencies/integration:
- Uses global `gicv5_global_data` and helper routines such as `gicv5_wait_for_op_atomic()`, `gicv5_init_lpis()`, `gicv5_init_lpi_domain()`, `gicv5_its_of_probe()/acpi_probe()`.
- Probed from DT child nodes compatible with `arm,gic-v5-irs` or ACPI MADT IRS entries.
- Acts as the IRS-side prerequisite before probing GICv5 ITS support.

Risks:
- IST memory sizing is highly formula-driven from hardware fields; mistakes in `lpi_id_bits`, `istsz`, or `l2sz` interpretation would corrupt LPI storage.
- Non-coherent systems rely on explicit PoC clean/invalidate around both IST contents and L1 entry validity transitions.
- `gicv5_irs_iste_alloc()` assumes serialization from irqdomain core root mutex, so callers outside that discipline would race L2 allocation.
- The first IRS sets several global properties (`virt_capable`, priority bits, SPI count); this assumes architectural consistency across all IRS instances.

Study notes:
- This file is newer and more self-contained than the GICv3 ITS code: probe/init is simpler, but the IST table math is the main thing to verify carefully.
- Read `gicv5_irs_init_ist()` together with the linear/two-level helpers to understand how hardware-reported capacities become concrete memory layouts.
