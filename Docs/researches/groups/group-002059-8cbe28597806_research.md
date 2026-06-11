## `sources/bpf-next/drivers/irqchip/irq-gic-v5-its.c`
- Purpose: GICv5 ITS driver that turns DeviceID/EventID pairs into LPIs for MSI/MSI-X, with OF and ACPI discovery paths.
- Important symbols: `gicv5_its_chip_data` owns the ITS MMIO base, device xarray, device-table config, and MSI-domain flags; `gicv5_its_dev` tracks one requester’s ITT, event bitmap, DeviceID, and translate-frame address. Core flows are `gicv5_its_device_register()`, `gicv5_its_irq_domain_alloc()/free()/activate()/deactivate()`, and the linear vs 2-level table allocators.
- Dependencies/integration: built on `arm-gic-v5.h`, the parent LPI domain from `gicv5_global_data.lpi_domain`, MSI domain helpers, IOMMU MSI preparation, and ACPI IORT token registration for translate frames. Cache maintenance is explicit via `gicv5_its_dcache_clean()` and invalidation commands.
- Risks/study notes: `gicv5_its_init_bases()` takes `noncoherent` but ignores it and instead consults OF state, which looks wrong for ACPI; it also dereferences `np->full_name` after `to_of_node(handle)` even when the handle may be non-OF. Study the device-table/ITT encoding macros and the invalidate/sync ordering, since correctness depends on exact cache and register sequencing.

## `sources/bpf-next/drivers/irqchip/irq-gic-v5-iwb.c`
- Purpose: GICv5 IWB driver that exposes wired interrupt inputs as a fixed-message MSI domain.
- Important symbols: `gicv5_iwb_chip_data`, `__gicv5_iwb_set_wire_enable()`, `gicv5_iwb_set_type()`, and `iwb_msi_template`. The chip controls wire enable state and trigger mode but delegates most IRQ semantics to the parent.
- Dependencies/integration: uses GICv5 MMIO register definitions, `gicv5_wait_for_op_atomic()`, and the MSI template/domain framework with `DOMAIN_BUS_WIRED_TO_MSI`. Probe is a platform driver with OF and ACPI match tables.
- Risks/study notes: firmware must already enable the IWB block or probe fails; `gicv5_iwb_write_msi_msg()` is intentionally empty because allocations use fixed message data; translation assumes OF or ACPI fwspecs only. Good file to study for “wired-to-MSI bridge” patterns.

## `sources/bpf-next/drivers/irqchip/irq-gic-v5.c`
- Purpose: core GICv5 irqchip implementation for PPIs, SPIs, LPIs, and per-CPU IPIs, including OF/ACPI bring-up and optional KVM maintenance IRQ wiring.
- Important symbols: global state in `gicv5_global_data`; LPI allocator wrappers `gicv5_alloc_lpi()/free_lpi()`; irq chips `gicv5_ppi_irq_chip`, `gicv5_spi_irq_chip`, `gicv5_lpi_irq_chip`, `gicv5_ipi_irq_chip`; domain ops for PPI/SPI/LPI/IPI; top-level `gicv5_handle_irq()`.
- Dependencies/integration: heavily coupled to `arm-gic-v5.h`, IRS helpers (`gicv5_irs_*`), ITS probing, arm64 sysregs/GIC instructions, cpuhotplug, ACPI MADT/IORT, and vgic glue when `CONFIG_KVM` is enabled.
- Risks/study notes: barrier usage is part of the ABI here, not an optimization detail; many paths assume FEAT_GCIE and correct IRS setup. Study domain translation and hierarchical allocation first, then the IRQ instruction sequences (`CDEN`, `CDDIS`, `CDDI`, `CDAFF`, `CDRCFG`) to understand how Linux maps generic irqchip operations onto GICv5 system instructions.

## `sources/bpf-next/drivers/irqchip/irq-gic.c`
- Purpose: classic ARM GICv1/v2 driver, including primary and cascaded instances, EOImode1 handling, SMP/IPI support, OF/ACPI init, and PM save/restore.
- Important symbols: `gic_chip_data`, `gic_chip`/`gic_chip_mode1`, `gic_handle_irq()`, `gic_init_bases()`, `gic_of_init()`, and the various PM helpers (`gic_dist_save/restore`, `gic_cpu_save/restore`).
- Dependencies/integration: relies on `irq-gic-common.h`, OF/ACPI parsing, KVM VGIC setup, static keys for quirks (`supports_deactivate_key`, `needs_rmw_access`, `frankengic_key`), and per-CPU SGI/IPI handling.
- Risks/study notes: this file contains a lot of legacy compatibility logic: aliased CPU interfaces, non-banked “franken-GIC” support, byte-write interconnect workarounds, and split EOI/Deactivate detection. If researching behavior, separate “normal GICv2 fast path” from the quirk and PM code first.

## `sources/bpf-next/drivers/irqchip/irq-goldfish-pic.c`
- Purpose: simple cascaded PIC for the MIPS Goldfish platform, exporting 32 child IRQs.
- Important symbols: `goldfish_pic_data`, `goldfish_pic_cascade()`, fixed register offsets, and a legacy IRQ domain starting at Linux IRQ base 8.
- Dependencies/integration: OF-only early init, generic chip support, chained parent IRQ handling, and direct MMIO reads of the pending bitmap.
- Risks/study notes: fixed legacy IRQ numbering (`GFPIC_IRQ_BASE`) is part of the interface; the handler just drains `IRQ_PENDING` and relies on generic chip mask/unmask support. Minimal driver, useful as a reference for a small cascaded controller.

## `sources/bpf-next/drivers/irqchip/irq-hip04.c`
- Purpose: HiSilicon HIP04 interrupt controller, structurally GIC-like but with its own CPU-target encoding and bring-up path.
- Important symbols: singleton `hip04_data`, `hip04_irq_chip`, `hip04_handle_irq()`, `hip04_irq_set_affinity()`, and the legacy domain/xlate logic.
- Dependencies/integration: reuses generic GIC helper routines from `irq-gic-common.h` for distributor/cpu configuration, but owns its own MMIO access patterns and SMP targeting.
- Risks/study notes: global singleton design and legacy IRQ descriptor allocation mean little dynamic isolation; affinity uses 16-bit target fields, unlike standard GIC byte routing. Study the custom `GIC_DIST_TARGET` packing and the `hip04_cpu_map` logic if you need CPU routing details.

## `sources/bpf-next/drivers/irqchip/irq-i8259.c`
- Purpose: legacy 8259A PIC support, including raw port programming, spurious IRQ handling, syscore suspend/resume, and optional OF chaining.
- Important symbols: `i8259A_chip`, `cached_irq_mask`, `init_8259A()`, `mask_and_ack_8259A()`, `__init_i8259_irqs()`, and `i8259_irq_dispatch()`.
- Dependencies/integration: x86/ISA I/O ports from `asm/i8259.h`, syscore hooks, legacy irqdomain creation, and optional chained operation under another interrupt controller.
- Risks/study notes: ordering is hardware-critical here: mask first, then specific EOI, with master/slave ordering preserved. Good study file for how Linux preserves PC legacy semantics while still fitting them into irqdomain and syscore frameworks.

## `sources/bpf-next/drivers/irqchip/irq-idt3243x.c`
- Purpose: driver for the IDT/Renesas 79RC3243x PIC, exposing 32 child IRQs behind one parent line.
- Important symbols: `idt_pic_data`, `idt_irq_dispatch()`, linear domain creation, and a single generic chip with mask/unmask over `IDT_PIC_IRQ_MASK`.
- Dependencies/integration: OF init, chained parent IRQ, generic chip helpers, and MMIO-backed pending/mask registers.
- Risks/study notes: dispatch filters pending with `~mask_cache`, so software mask cache correctness matters; there is no explicit teardown path. Small, direct example of linear domain plus generic chip allocation.

## `sources/bpf-next/drivers/irqchip/irq-imgpdc.c`
- Purpose: Imagination PDC wake controller, exposing peripheral wake lines and syswake lines through one IRQ domain.
- Important symbols: `pdc_intc_priv`, `perip_irq_mask()/unmask()`, `syswake_irq_set_type()`, `pdc_irq_set_wake()`, and the two chained handlers `pdc_intc_perip_isr()` / `pdc_intc_syswake_isr()`.
- Dependencies/integration: platform driver, generic irq chips with multiple chip types, parent IRQ wake propagation, and PDC route/config registers.
- Risks/study notes: domain size is fixed at 16 while `num-perips`/`num-syswakes` are each limited to `SYS0_HWIRQ` independently, so read the hwirq layout carefully. The cached `irq_route` under raw spinlock is central because wake-routing and interrupt-routing bits share one register.

## `sources/bpf-next/drivers/irqchip/irq-imx-gpcv2.c`
- Purpose: i.MX GPCv2 wakeup/mask controller layered on top of the parent GIC as a hierarchical domain.
- Important symbols: `gpcv2_irqchip_data`, IMR register selection via `gpcv2_idx_to_reg()`, custom mask/unmask/set_wake callbacks, syscore save/restore, and `imx_gpcv2_domain_alloc()`.
- Dependencies/integration: requires a parent irqdomain, uses OF compatibility data to decide core count, registers itself as default domain, and deliberately avoids propagating wake to the parent GIC.
- Risks/study notes: wakeup bit polarity is inverted in stored masks, so the code reads more clearly than the hardware. The singleton `imx_gpcv2_instance` and the `OF_POPULATED` reset are notable integration choices because this irqchip coexists with later GPC power-domain probing.

## `sources/bpf-next/drivers/irqchip/irq-imx-intmux.c`
- Purpose: i.MX INTMUX driver that multiplexes up to 8 groups of 32 input interrupts into separate output IRQs/channels.
- Important symbols: `intmux_data`, per-channel `intmux_irqchip_data`, `CHANIER/CHANIPR`, `imx_intmux_irq_handler()`, per-channel linear domains, and runtime PM save/restore of channel enable registers.
- Dependencies/integration: platform driver with `ipg` clock, chained handlers per output IRQ, PM runtime, and per-channel domain `.select()` using the second DT cell.
- Risks/study notes: each channel gets its own domain on the same fwnode, so correct `.select()` behavior is essential; probe failure cleanup is shallow once domains are created. Study this file for a clean “fan-in mux” design with one domain per output channel.

## `sources/bpf-next/drivers/irqchip/irq-imx-irqsteer.c`
- Purpose: i.MX/NXP IRQSTEER driver that routes large interrupt banks into multiple output IRQs.
- Important symbols: `irqsteer_data`, `CHANMASK/CHANSTATUS/CHANCTRL`, `imx_irqsteer_irq_handler()`, `imx_irqsteer_get_hwirq_base()`, and PM save/restore helpers.
- Dependencies/integration: platform driver, `ipg` clock, PM runtime-backed bus locking in the irqchip, OF properties `fsl,num-irqs` and `fsl,channel`, and optional `IRQSTEER_QUIRK_NO_CHANCTRL`.
- Risks/study notes: `reg_num` is computed with truncating division by 32, so non-multiple-of-32 inputs would be suspicious; in the chained handler, the `hwirq < 0` error path returns without `chained_irq_exit()`, which looks like a real bug. The handler processes outputs in 64-input chunks backed by two 32-bit status registers.

## `sources/bpf-next/drivers/irqchip/irq-imx-mu-msi.c`
- Purpose: uses the NXP/Freescale Message Unit as a 4-vector MSI controller.
- Important symbols: `imx_mu_msi`, per-SoC `imx_mu_dcfg` register-layout tables, `imx_mu_msi_parent_chip`, `imx_mu_msi_domain_irq_alloc()/free()`, and the msi-lib parent ops.
- Dependencies/integration: runtime PM, optional PM domains for processor sides A/B, chained parent IRQ handling, and MSI library helpers. The parent MSI domain is created with `msi_create_parent_irq_domain()`.
- Risks/study notes: capacity is only `IMX_MU_CHANS == 4`; affinity is explicitly unsupported; masking/unmasking works by toggling receive interrupt enable bits. Good study file for a compact mailbox-backed MSI implementation and for versioned register-layout abstraction.

## `sources/bpf-next/drivers/irqchip/irq-ingenic-tcu.c`
- Purpose: IRQ controller front-end for the Ingenic timer/counter unit, cascading timer flag registers into Linux IRQs.
- Important symbols: `ingenic_tcu_intc_cascade()`, custom generic-chip callbacks that ACK via `TFCR`, enable via `TMCR`, disable via `TMSR`, and one linear domain covering 32 timer bits.
- Dependencies/integration: regmap from the TCU syscon/MFD layer, generic irqchip support, and multiple parent IRQ lines that all use the same chained handler.
- Risks/study notes: the same handler is intentionally attached to every parent line and discovers the active timer bits by reading TFR/TMR, so the parent line itself is mostly a wakeup source. `struct ingenic_tcu` contains a `clk` field unused in this file.

## `sources/bpf-next/drivers/irqchip/irq-ingenic.c`
- Purpose: main Ingenic XBurst interrupt controller driver with 1-chip or 2-chip variants.
- Important symbols: `ingenic_intc_data`, `intc_cascade()`, per-chip generic chip configuration over `JZ_REG_INTC_*`, and `ingenic_intc_of_init()` as the common constructor.
- Dependencies/integration: OF-only, one requested parent IRQ used as a cascade source, linear domain with one generic chip per 32 interrupts, and wake support through generic chip helpers.
- Risks/study notes: uses `request_irq()` rather than a chained handler, so interrupt threading/suspend semantics differ from many simple cascaded irqchips; no explicit teardown exists. Straightforward example of multi-bank generic-chip setup.

## `sources/bpf-next/drivers/irqchip/irq-ixp4xx.c`
- Purpose: primary interrupt controller for Intel IXP4xx SoCs, with 32-IRQ and 64-IRQ variants.
- Important symbols: singleton `ixirq`, `ixp4xx_irq_setup()`, `ixp4xx_handle_irq()`, `ixp4xx_irq_mask()/unmask()`, and the hierarchical linear domain allocator.
- Dependencies/integration: OF init, arch exception handler installation, direct MMIO access to ICIP/ICMR/ICLR registers, and optional GPIO child irqchips above this domain.
- Risks/study notes: no separate ACK operation because this controller is treated as level/high only; type-setting is intentionally restrictive. The domain is hierarchical specifically so downstream GPIO irqchips can sit beneath it cleanly.

## `sources/bpf-next/drivers/irqchip/irq-jcore-aic.c`
- Purpose: J-Core cpu-local AIC1/AIC2 domain setup for local interrupt vectors.
- Important symbols: `handle_jcore_irq()` wrapper that chooses percpu vs non-percpu handling at runtime, `jcore_aic_irqdomain_map()`, global `jcore_aic` chip, and AIC1 priority initialization through `JCORE_AIC1_INTPRI_REG`.
- Dependencies/integration: OF legacy domain allocation, per-CPU MMIO mapping for AIC1 initialization, and fixed hardware IRQ ranges (`16..127` or `64..127` depending on compatible).
- Risks/study notes: dummy mask/unmask callbacks are required only to satisfy the irqchip API; hardware masking is effectively CPU-global, not per-source. This file is mostly about domain plumbing and Linux handler choice, not deep controller control.

## `sources/bpf-next/drivers/irqchip/irq-keystone.c`
- Purpose: TI Keystone IRQ source-aggregation controller built around a syscon register that reports pending source bits.
- Important symbols: `keystone_irq_device`, software `mask` field, `keystone_irq_handler()`, and the 28-source domain (`BIT_OFS` removes low 4 bits from the register encoding).
- Dependencies/integration: platform driver, syscon/regmap access, one requested parent IRQ, and a linear irqdomain with direct `handle_level_irq`.
- Risks/study notes: mask/unmask only modify the driver’s cached `mask`, not hardware state, so masked sources still trigger the parent and are filtered in software. The handler self-acks by writing the pending bitmap back to the syscon register before dispatching child IRQs.

## `sources/bpf-next/drivers/irqchip/irq-lan966x-oic.c`
- Purpose: outbound interrupt controller for Microchip LAN966x, with 86 source IRQs spread over three banks.
- Important symbols: `lan966x_oic_chip_regs`, `lan966x_oic_irq_startup()/shutdown()`, banked generic-chip init via `lan966x_oic_chip_init()`, and `lan966x_oic_irq_handler_domain()` using IDENT registers.
- Dependencies/integration: platform driver, `devm_irq_domain_instantiate()`, generic chip domain construction, and one chained parent IRQ.
- Risks/study notes: startup/shutdown do more than mask state: they also map/unmap sources to a destination interrupt by editing MAP registers. The register tables are hardwired for destination 0, so this is currently a single-destination design.

## `sources/bpf-next/drivers/irqchip/irq-loongarch-avec.c`
- Purpose: LoongArch AVEC interrupt/MSI controller that allocates per-CPU interrupt vectors and composes MSI target addresses accordingly.
- Important symbols: global `loongarch_avec`, `irq_map` per CPU/vector, `avecintc_data` migration state, `avecintc_alloc_vector()`, `avecintc_set_affinity()`, `avecintc_irq_dispatch()`, and the irq-matrix allocator.
- Dependencies/integration: parent cascade on `INT_AVEC`, LoongArch CSR/IOCSR access, cpuhotplug, irq-matrix, and MSI-lib domain selection. ACPI parsing provides the base MSI message address.
- Risks/study notes: SMP vector migration is the hard part here; pending-list synchronization and delayed freeing of old vectors are correctness-critical. Study the vector lifecycle first, then the MSI address composition, since Linux IRQ numbers are not the same thing as AVEC vectors in this driver.

## `sources/bpf-next/drivers/irqchip/irq-loongarch-cpu.c`
- Purpose: primary LoongArch CPU interrupt controller domain, plus ACPI cascade wiring into liointc/eiointc/avec and PCH subdomains.
- Important symbols: global `irq_domain`, `cpuintc_handle`, `cpu_irq_controller`, `handle_cpu_irq()`, and ACPI helpers `lpic_get_gsi_domain_id()` / `lpic_gsi_to_irq()`.
- Dependencies/integration: OF or ACPI init, CSR ECFG/ESTAT masking, and downstream initialization of Loongson-specific external interrupt controllers.
- Risks/study notes: GSI routing depends on several external domain-handle globals (`liointc_handle`, `pch_lpc_handle`, `pch_pic_handle[]`), so this file is central integration glue rather than a self-contained irqchip. CPU IRQs are mapped as percpu IRQs only.

## `sources/bpf-next/drivers/irqchip/irq-loongson-eiointc.c`
- Purpose: Loongson extended I/O interrupt controller with node-aware routing, CPU affinity programming, ACPI/OF init, and cascade into PCH PIC/MSI domains.
- Important symbols: `eiointc_priv`, routing helpers `eiointc_set_irq_route()` / `veiointc_set_irq_route()`, `eiointc_router_init()`, `eiointc_irq_dispatch()`, domain ops, and ACPI discovery/registration helpers.
- Dependencies/integration: LoongArch IOCSR/CSR access, cpuhotplug, syscore resume, MADT parsing for EIO/BIO/MSI PICs, and optional virtualization feature detection for encoded CPU routing.
- Risks/study notes: topology assumptions are everywhere: nodes, cores per node, flatmode vs non-flatmode, and virtual-extension capabilities all affect register programming. This is the main routing fabric for external interrupts on Loongson, so study `route_info`, ISR bank handling, and ACPI cascade setup together rather than in isolation.
