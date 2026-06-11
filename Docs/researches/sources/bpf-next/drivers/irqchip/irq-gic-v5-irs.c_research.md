# Research: sources/bpf-next/drivers/irqchip/irq-gic-v5-irs.c

Source group: `group-002058-7f1992ad4d19`
Grouped report: `Docs/researches/groups/group-002058-7f1992ad4d19_research.md`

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
