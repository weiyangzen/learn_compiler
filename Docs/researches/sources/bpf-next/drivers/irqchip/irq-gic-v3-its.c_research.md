# Research: sources/bpf-next/drivers/irqchip/irq-gic-v3-its.c

Source group: `group-002058-7f1992ad4d19`
Grouped report: `Docs/researches/groups/group-002058-7f1992ad4d19_research.md`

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
