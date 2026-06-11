## `sources/bpf-next/drivers/irqchip/irq-loongson-htpic.c`
- Purpose: early-init IRQCHIP driver for Loongson HTPIC, exposing 16 cascaded PIC lines behind up to 4 parent interrupts.
- Important symbols: `struct loongson_htpic`, `htpic_irq_dispatch()`, `htpic_reg_init()`, `htpic_of_init()`, `IRQCHIP_DECLARE(..., "loongson,htpic-1.0", ...)`. `HTINT_EN_OFF` controls vector enable registers; only vector block 0 is enabled for PIC use.
- Dependencies/integration: maps MMIO with `of_iomap()`, builds child domain via `__init_i8259_irqs()`, then chains parent IRQs with `irq_set_chained_handler_and_data()`. Resume path replays register init through `syscore`.
- Risks: singleton global `htpic` means only one instance; dispatcher treats bits `>15` as spurious even though it acks a 32-bit pending register; no teardown path; resume reinitializes instead of restoring a saved mask state.
- Study notes: note the “ack all pending first” pattern in `htpic_irq_dispatch()` to prevent flood; this file is a thin bridge from HT interrupt status bits into a preexisting i8259 IRQ domain.

## `sources/bpf-next/drivers/irqchip/irq-loongson-htvec.c`
- Purpose: IRQ domain + chained dispatcher for Loongson HyperTransport interrupt vectors, supporting up to 8 parent lines and 32 vectors per register.
- Important symbols: `struct htvec`, `htvec_irq_dispatch()`, `htvec_ack_irq()/mask/unmask`, `htvec_domain_alloc/free`, `htvec_init()`, OF and ACPI init paths. `saved_vec_en[]` preserves enable registers over suspend.
- Dependencies/integration: depends on `irq-loongson.h` ACPI helpers (`pch_pic_acpi_init`, `pch_msi_acpi_init`), uses linear irq domain and edge handlers, registers chained handlers for each parent cascade line.
- Risks: global `htvec_priv` is assumed for suspend/ACPI cascade parsing; `htvec_suspend()` only saves enable state, not pending causes; OF init does not reject `num_parents == 0` explicitly before `htvec_init()`.
- Study notes: this is the fan-out stage above PCH PIC/MSI under ACPI; vector number is `bit + 32 * parent_index`, so parent lines partition the hwirq space into banks.

## `sources/bpf-next/drivers/irqchip/irq-loongson-liointc.c`
- Purpose: Loongson Local IO Interrupt Controller driver for 32 local IRQs distributed across up to 4 parent interrupt lines and 4 cores.
- Important symbols: `struct liointc_priv`, `liointc_chained_handle_irq()`, `liointc_set_type()`, `liointc_suspend()/resume()`, `liointc_domain_xlate()`, `liointc_init()`. `map_cache[]` programs routing of each source to parent/core.
- Dependencies/integration: uses generic-chip helpers (`irq_alloc_domain_generic_chips`), depends on platform CPU-ID helpers and `loongson_sysconf.boot_cpu_id`, and under ACPI cascades further into `htvec_acpi_init()`.
- Risks: several globals (`parent_irq[]`, `parent_int_map[]`, `liointc_handle`) make instance handling stateful; revision 2 remaps per-core ISR windows opportunistically by `reg-names`; erratum handling hardcodes fake pending bit 10.
- Study notes: the domain is linear but trigger behavior is delegated through generic-chip alt chip types; the core/parent routing model is more complex than simple mask/ack controllers.

## `sources/bpf-next/drivers/irqchip/irq-loongson-pch-lpc.c`
- Purpose: LPC interrupt controller for Loongson PCH, with static 1:1 legacy IRQ mapping for 16 LPC lines.
- Important symbols: `struct pch_lpc`, `lpc_irq_ack/mask/unmask/set_type`, `lpc_irq_dispatch()`, `pch_lpc_reset()`, `pch_lpc_init()`. `irq_domain_create_legacy()` is central because IRQs 0-15 must stay fixed.
- Dependencies/integration: chains one parent interrupt, exposes a legacy domain to consumers, and stores suspend state via `syscore`. ACPI creates a named fwnode and maps the parent via `irq_create_fwspec_mapping()`.
- Risks: reset clears 18 bits while `LPC_COUNT` is 16; singleton globals (`pch_lpc_priv`, `pch_lpc_handle`); `pch_lpc_init()` returns `-ENOMEM` for multiple failure causes.
- Study notes: unlike most hierarchical irqchips here, this is intentionally legacy-mapped because the block is i8259-compatible from software’s perspective.

## `sources/bpf-next/drivers/irqchip/irq-loongson-pch-msi.c`
- Purpose: MSI allocator/domain layer for Loongson PCH MSI vectors, allocating hwirq regions from a bitmap and composing doorbell messages.
- Important symbols: `struct pch_msi_data`, `pch_msi_allocate_hwirq()/free_hwirq()`, `pch_msi_compose_msi_msg()`, `pch_msi_middle_domain_alloc/free`, `pch_msi_parent_ops`, `pch_msi_init()`.
- Dependencies/integration: builds an intermediate MSI parent domain over an existing parent IRQ domain using `msi_create_parent_irq_domain()`, and relies on `irq-msi-lib` selection/init helpers.
- Risks: `nr_pics` and `pch_msi_handle[]` are global shared state; `middle_domain_alloc` allocates parent IRQs one-by-one and frees partial state on error, so correctness depends on that unwind path; ACPI lookup by PCI segment depends on external `msi_group[]`.
- Study notes: the split between “middle domain” and parent domain is standard Linux MSI stacking; hardware doorbell address is fixed per PIC, while vector number comes from allocated `hwirq`.

## `sources/bpf-next/drivers/irqchip/irq-loongson-pch-pic.c`
- Purpose: PCH PIC controller mapping wired PCH interrupts into HT vectors, with hierarchical parent allocation and per-source polarity/edge programming.
- Important symbols: `struct pch_pic`, mapping table `table[]`, `pch_pic_domain_translate()`, `pch_pic_alloc()`, `pch_pic_set_type()`, `pch_pic_reset()`, ACPI helpers including `find_pch_pic()`.
- Dependencies/integration: hierarchical domain whose parent is HT vector space; writes vector IDs into `PCH_INT_HTVEC()` and route bytes into `PCH_INT_ROUTE()`. ACPI path can also cascade LPC setup.
- Risks: dynamic `table[]` assignment means hwirq numbering is software-defined and stateful per allocation order; globals `pch_pic_priv[]`, `pch_pic_handle[]`, `nr_pics` coordinate multi-PIC systems; suspend saves only mask/polarity/edge, not routing table state explicitly.
- Study notes: this is a translation layer rather than a simple status/mask chip; “real” hardware bit positions and Linux hwirqs are decoupled by `table[]`.

## `sources/bpf-next/drivers/irqchip/irq-loongson.h`
- Purpose: shared declarations for Loongson irqchip ACPI initialization helpers.
- Important symbols: prototypes for `liointc_acpi_init`, `eiointc_acpi_init`, `avecintc_acpi_init`, `htvec_acpi_init`, `pch_lpc_acpi_init`, `pch_pic_acpi_init`, `pch_msi_acpi_init`, `pch_msi_acpi_init_avec`, and `find_pch_pic`.
- Dependencies/integration: all users are Loongson irqchip source files coordinating ACPI MADT parsing and cross-controller bring-up.
- Risks: header shows tight cross-file coupling; the unused/undeclared-in-snippet implementations (`eiointc_acpi_init`, `avecintc_acpi_init`) live elsewhere, so subset understanding is incomplete.
- Study notes: useful map of the Loongson interrupt stack ordering under ACPI.

## `sources/bpf-next/drivers/irqchip/irq-lpc32xx.c`
- Purpose: NXP LPC32xx MIC/SIC interrupt controller support, with one top-level MIC and optional cascaded SIC blocks.
- Important symbols: `struct lpc32xx_irq_chip`, register helpers `lpc32xx_ic_read/write`, IRQ ops `mask/unmask/ack/set_type`, top-level `lpc32xx_handle_irq()`, cascade `lpc32xx_sic_handler()`, `lpc32xx_of_ic_init()`.
- Dependencies/integration: OF-only, linear irq domain, MIC installs `set_handle_irq()`, SIC instances parse multiple parent IRQs and attach chained handlers.
- Risks: global `lpc32xx_mic_irqc` assumes one MIC; SIC chaining loops through all parent IRQs without explicit error handling; type handling logs unsupported types but otherwise expects classic level/edge semantics.
- Study notes: a straightforward split design: MIC is root exception handler, SICs are second-level demuxers.

## `sources/bpf-next/drivers/irqchip/irq-ls-extirq.c`
- Purpose: Layerscape external IRQ multiplexer that sits above a parent GIC domain and rewrites polarity/edge in an INTPCR register.
- Important symbols: `struct ls_extirq_data`, `ls_extirq_intpcr_rmw()`, `ls_extirq_set_type()`, `ls_extirq_domain_alloc()`, `ls_extirq_parse_map()`, `ls_extirq_probe()`.
- Dependencies/integration: parses DT `interrupt-map` into cached parent `irq_fwspec` entries, then allocates hierarchical child IRQs against those precomputed parent specs.
- Risks: limited to `MAXIRQ=12`; hardware bit numbering differs for LS1021A/LS1043A versus others; driver trusts `interrupt-map` formatting heavily and returns generic `-EINVAL` for many malformed cases.
- Study notes: the notable pattern is pre-parsing firmware interrupt-map into `priv->map[]`, avoiding per-allocation OF walking later.

## `sources/bpf-next/drivers/irqchip/irq-ls-scfg-msi.c`
- Purpose: Freescale Layerscape SCFG MSI controller, allocating MSI vectors from MSIR blocks and forwarding them via chained GIC IRQs.
- Important symbols: `struct ls_scfg_msi`, `struct ls_scfg_msir`, boot param `lsmsi`, `ls_scfg_msi_compose_msg()`, `ls_scfg_msi_set_affinity()`, `ls_scfg_msi_domain_irq_alloc/free()`, `ls_scfg_msi_irq_handler()`, `ls_scfg_msi_setup_hwirq()`.
- Dependencies/integration: creates a parent MSI domain with `msi_lib_init_dev_msi_info`; uses `iommu_dma_prepare_msi()`, OF IRQ count for MSIR count, and chained handlers per MSIR register.
- Risks: affinity mode changes allocation semantics and depends on CPU/MSIR count matching; `for_each_set_bit_from(pos, &val, size)` operates on a local scalar bitmap, so bit ordering logic matters; probe ignores return value of `ls_scfg_msi_setup_hwirq()`.
- Study notes: hardware hwirq encoding combines bit index and MSIR/shared-register-select using `ibs_shift`; that encoding is central to understanding dispatch and message composition.

## `sources/bpf-next/drivers/irqchip/irq-ls1x.c`
- Purpose: Loongson-1 interrupt controller driver using generic-chip infrastructure for 32 local IRQs behind one parent IRQ.
- Important symbols: `struct ls1x_intc_priv`, `ls1x_chained_handle_irq()`, `ls_intc_set_type()`, `ls1x_intc_of_init()`, register constants `LS_REG_INTC_*`.
- Dependencies/integration: OF-only, linear domain with two generic chip types (`IRQ_TYPE_LEVEL_MASK` and `IRQ_TYPE_EDGE_BOTH`), chained from a parent interrupt.
- Risks: domain host data is passed as `NULL` to `irq_domain_create_linear()` and state is instead kept externally in `priv`; `ls_intc_set_type()` performs read-modify-write without locking.
- Study notes: good example of `irq_setup_alt_chip()`-driven trigger switching between preallocated generic chip types.

## `sources/bpf-next/drivers/irqchip/irq-madera.c`
- Purpose: regmap-backed interrupt controller integration for Cirrus Logic Madera codecs.
- Important symbols: static `madera_irqs[]`, `madera_irq_chip` (`regmap_irq_chip`), PM hooks `madera_suspend*/resume*`, `madera_irq_probe()/remove()`.
- Dependencies/integration: depends on the parent MFD `struct madera`, `regmap_add_irq_chip()`, runtime PM, and IRQ trigger information either from pdata or parent IRQ descriptor.
- Risks: driver rejects edge-triggered host IRQs entirely; PM logic temporarily disables the host IRQ because runtime PM access to codec registers is unavailable during system suspend/resume windows.
- Study notes: unlike most files here, this delegates almost all register-level interrupt bookkeeping to regmap-irq infrastructure.

## `sources/bpf-next/drivers/irqchip/irq-mbigen.c`
- Purpose: HiSilicon MBIGEN v2 wired-to-MSI bridge, creating MSI device domains per child interrupt-controller.
- Important symbols: hwirq/register helpers `get_mbigen_vec_reg/type_reg/clear_reg`, chip callbacks `mbigen_eoi_irq`, `mbigen_set_type`, `mbigen_write_msi_msg`, MSI template `mbigen_msi_template`, OF/ACPI domain creation helpers.
- Dependencies/integration: uses `msi_create_device_irq_domain()` over an existing device MSI parent, supports both OF child nodes and ACPI property-driven instantiation.
- Risks: reserved pin range 0-63 is hard-excluded; `mbigen_write_msi_msg()` only updates event ID, assuming doorbell address is pre-encoded in hardware; OF path creates child platform devices and requires each child to expose `num-pins`.
- Study notes: this is a good example of wired interrupts represented as MSI descriptors with device-owned `icookie.value` carrying the requested pin.

## `sources/bpf-next/drivers/irqchip/irq-mchp-eic.c`
- Purpose: Microchip SAMA7G5 external interrupt controller with 2 lines, hierarchical over GIC and clock-aware suspend support.
- Important symbols: `struct mchp_eic`, `mchp_eic_irq_mask/unmask/set_type/set_wake`, `mchp_eic_domain_alloc()`, suspend/resume syscore hooks, `IRQCHIP_PLATFORM_DRIVER_*`.
- Dependencies/integration: reads parent IRQ specs from DT, builds parent `GIC_SPI` fwspecs, programs SCFG polarity/level bits locally, and manages `pclk`.
- Risks: singleton global `eic`; only 2 interrupts supported; clock disable on suspend depends on no wake sources being armed; falling/low types are emulated by local polarity inversion while parent remains rising/high.
- Study notes: the split between child-visible trigger type and parent-visible trigger type is explicit in both `irq_set_type` and `domain_alloc`.

## `sources/bpf-next/drivers/irqchip/irq-meson-gpio.c`
- Purpose: Amlogic Meson GPIO interrupt multiplexer, routing many GPIO hwirqs onto a limited number of GIC interrupt channels.
- Important symbols: `struct meson_gpio_irq_params`, per-SoC parameter tables, channel allocator `meson_gpio_irq_request_channel()/release_channel()`, register programming helpers, `meson_gpio_irq_domain_alloc/free()`.
- Dependencies/integration: hierarchical over GIC SPI domain, OF-only, with SoC-specific mux and trigger programming supplied through `irq_ctl_ops`.
- Risks: channel scarcity is fundamental; allocation order determines channel assignment; both-edge support is SoC-specific and sometimes routed through nonintuitive register layouts (`edge_both_offset`, alternate regs).
- Study notes: key mental model is “GPIO pin -> scarce channel -> parent GIC SPI”; stored chip data is a pointer into `channel_irqs[]`, which doubles as both channel identity and parent hwirq source.

## `sources/bpf-next/drivers/irqchip/irq-mips-cpu.c`
- Purpose: base MIPS CPU interrupt controller and optional software-IPI domain for MIPS MT systems.
- Important symbols: `mips_cpu_irq_controller`, `mips_mt_cpu_irq_controller`, `plat_irq_dispatch()`, `mips_cpu_intc_map()`, `mips_cpu_ipi_alloc()`, `mips_cpu_register_ipi_domain()`, `__mips_cpu_irq_init()`.
- Dependencies/integration: directly manipulates CP0 status/cause, creates legacy IRQ domain for 8 CPU interrupt sources, optionally hierarchical IPI domain on top.
- Risks: IPI allocator only has two software interrupt lines; parent and child domain both get chip/hwirq installed in `mips_cpu_ipi_alloc()`, so assumptions about shared virq layout are tight; no explicit free rollback in partial alloc failures.
- Study notes: root dispatch chooses `ipi_domain` for IRQs `<2` only when `CONFIG_GENERIC_IRQ_IPI` is enabled, otherwise all lines use the base CPU domain.

## `sources/bpf-next/drivers/irqchip/irq-mips-gic.c`
- Purpose: full-featured MIPS GIC driver for local/shared interrupts, affinity routing, cluster-aware programming, and optional IPI allocation from shared interrupts.
- Important symbols: global `mips_gic_base`, `pcpu_masks`, `gic_handle_local_int()/gic_handle_shared_int()`, mask/unmask/ack/type/affinity callbacks, domain ops, `gic_register_ipi_domain()`, `gic_of_init()`.
- Dependencies/integration: depends heavily on MIPS CPS/CM accessors, VEIC/EIC mode, CPU hotplug, OF properties like `mti,reserved-cpu-vectors` and optional reserved IPI vectors.
- Risks: substantial global mutable state; multi-cluster redirection requires careful lock discipline with `gic_irq_lock_cluster()`/CM redirect block; several paths rely on remote-cluster register programming matching current effective affinity.
- Study notes: separate notions matter: local vs shared hwirq spaces, CPU pin vs vector, cluster-local vs redirected register access, and Linux IPI allocation carved from shared interrupts.

## `sources/bpf-next/drivers/irqchip/irq-mmp.c`
- Purpose: Marvell MMP ICU interrupt controller support, including root ICU and secondary mux interrupt domains.
- Important symbols: `struct icu_chip_data`, `icu_mask_ack_irq/mask/unmask`, `icu_mux_irq_demux()`, `mmp_init_bases()`, root handlers `mmp_handle_irq()/mmp2_handle_irq()`, mux init `mmp2_mux_of_init()`.
- Dependencies/integration: OF-only, linear domains, root ICU installs exception handler; mux controllers chain off a cascade IRQ and expose additional linear domains.
- Risks: global fixed-size `icu_data[MAX_ICU_NR]` and `max_icu_nr`; mux “reg” property is historically offsets, not normal bus addresses; root IRQ numbering uses created mappings and stores first mapping as `virq_base`.
- Study notes: file mixes several SoC generations with different route bits and top-level pending register formats; secondary ICUs are handled by software demux over status/mask windows.

## `sources/bpf-next/drivers/irqchip/irq-mscc-ocelot.c`
- Purpose: generic-chip based IRQ controller for multiple Microsemi switch families (Ocelot, Serval, Luton, Jaguar2) with per-family register layouts.
- Important symbols: `struct chip_props`, per-family props tables, `ocelot_irq_unmask()`, `ocelot_irq_handler()`, `vcoreiii_irq_init()`.
- Dependencies/integration: OF-only early IRQCHIP declarations, linear domain + generic-chip, one parent cascade IRQ.
- Risks: behavior differences are encoded via flags and offsets only; edge-mode sticky clearing in `ocelot_irq_unmask()` relies on trigger registers being readable/meaningful across replicated banks; family mismatch in DT data would misprogram offsets silently.
- Study notes: compact example of using `domain->host_data` to carry hardware layout metadata rather than per-instance mutable state.

## `sources/bpf-next/drivers/irqchip/irq-msi-lib.c`
- Purpose: shared MSI domain helper library for selecting parent domains and initializing child MSI domain info.
- Important symbols: `msi_lib_init_dev_msi_info()`, `msi_lib_irq_domain_select()`.
- Dependencies/integration: used by multiple parent MSI providers in this subset (`pch_msi`, `gicp`, `odmi`, `sei`, etc.); manipulates `msi_domain_info`, `msi_parent_ops`, chip callbacks, and bus tokens.
- Risks: strict assumptions about bus token matching and presence of `irq_write_msi_msg`; misuse triggers `WARN_ON_ONCE` rather than graceful fallback; affinity callback is auto-added unless `MSI_FLAG_NO_AFFINITY`.
- Study notes: important infrastructure file: explains how parent MSI flags propagate downward and why many domain `select` ops in these drivers simply delegate here.

## `sources/bpf-next/drivers/irqchip/irq-mst-intc.c`
- Purpose: MediaTek/MStar interrupt controller shim over a parent domain, with mask/polarity control and optional EOI register.
- Important symbols: `struct mst_intc_chip_data`, `mst_set_irq()/mst_clear_irq()`, `mst_intc_mask/unmask/eoi`, `mst_irq_chip_set_type()`, PM polarity save/restore, `mst_intc_domain_alloc()`.
- Dependencies/integration: hierarchical OF-only domain, parent-visible IRQs are remapped through `mstar,irqs-map-range`, syscore PM support stores polarity for all registered instances.
- Risks: PM support tracks all instances in a global list; parent trigger is always forced to `IRQ_TYPE_LEVEL_HIGH` even for edge/falling child requests; `no_eoi` DT flag changes semantics at runtime.
- Study notes: hardware latches edge IRQs so parent sees level-high; that explains the forced parent trigger type and local polarity conversion.

## `sources/bpf-next/drivers/irqchip/irq-mtk-cirq.c`
- Purpose: MediaTek CIRQ controller used as a low-power interrupt recorder/forwarder above a parent GIC domain.
- Important symbols: register-offset tables `mtk_cirq_regoffs_v1/v2`, `mtk_cirq_mask/unmask/set_type`, `mtk_cirq_domain_translate/alloc`, suspend/resume syscore callbacks.
- Dependencies/integration: hierarchical OF-only domain, global `cirq_data`, parent types delegated to GIC, suspend path enables edge-only recording and resume flushes recorded interrupts back upward.
- Risks: singleton global instance; suspend logic deliberately preserves interrupts that become pending between `arch_suspend_disable_irqs()` and its own callback, which is subtle and easy to regress; type programming directly twiddles local polarity/sense then calls parent `irq_set_type`.
- Study notes: this controller is more about suspend-time interrupt capture than regular active-mode routing.

## `sources/bpf-next/drivers/irqchip/irq-mtk-sysirq.c`
- Purpose: MediaTek sysirq polarity-inversion layer above a parent interrupt controller.
- Important symbols: `struct mtk_sysirq_chip_data`, `mtk_sysirq_set_type()`, domain alloc/translate ops, arrays `intpol_bases`, `intpol_idx`, `which_word`.
- Dependencies/integration: hierarchical OF-only domain; probe can map multiple INTPOL register windows and precomputes which base/word each hwirq belongs to for fast `set_type`.
- Risks: memory footprint scales with total INTPOL bits; only polarity inversion is implemented locally, while masking/EOI are parent passthrough; no bounds check in alloc beyond whatever parent or precomputed tables imply.
- Study notes: the precomputed lookup tables are the main implementation idea; child low/falling types are converted into high/rising parent types by polarity inversion.

## `sources/bpf-next/drivers/irqchip/irq-mvebu-gicp.c`
- Purpose: Marvell GICP MSI parent domain that allocates from SPI ranges and composes two-message MSI payloads (set/clear).
- Important symbols: `struct mvebu_gicp`, `gicp_idx_to_spi()`, `gicp_compose_msi_msg()`, `gicp_irq_domain_alloc/free()`, `gicp_msi_parent_ops`, `mvebu_gicp_probe()`.
- Dependencies/integration: platform MSI parent stacked over a GIC domain, uses `marvell,spi-ranges` to describe available SPIs, and clears pending interrupts in the hardware window at probe.
- Risks: only one hwirq allocated per request path despite `nr_irqs` parameter; `gicp_compose_msi_msg()` writes a two-entry MSI message array, so callers must support level-MSI style paired messages; bitmap index must be translated through potentially fragmented SPI ranges.
- Study notes: this is a range allocator, not a demuxer; the physical register block itself acts as the MSI doorbell target.

## `sources/bpf-next/drivers/irqchip/irq-mvebu-icu.c`
- Purpose: Marvell ICU wired-to-MSI bridge supporting NSR and SEI subsets, with legacy one-node binding compatibility.
- Important symbols: `struct mvebu_icu`, `struct mvebu_icu_msi_data`, `mvebu_icu_translate()`, `mvebu_icu_init()`, `mvebu_icu_write_msi_msg()`, MSI templates for NSR/SEI, subset probe, root probe.
- Dependencies/integration: creates MSI device domains under platform MSI parents; programs ICU `INT_CFG` entries when MSI messages are written; child subset devices come either from subnodes or a legacy self-probe path.
- Risks: legacy/new binding duality is handled by a static jump label, so mixed bindings are not supported; one-time domain initialization depends on first nonzero MSI message; SATA ports 0/1 are forcibly aliased to the same GIC interrupt programming.
- Study notes: critical distinction is NSR level-MSI vs SEI edge-MSI, reflected both in templates and in which set/clear address registers are initialized.

## `sources/bpf-next/drivers/irqchip/irq-mvebu-odmi.c`
- Purpose: Marvell ODMI MSI parent domain allocating up to 8 interrupts per ODMI frame and translating them into parent GIC SPIs.
- Important symbols: `struct odmi_data`, `odmi_compose_msi_msg()`, `odmi_irq_domain_alloc/free()`, `odmi_msi_parent_ops`, `mvebu_odmi_init()`.
- Dependencies/integration: early OF IRQCHIP init, builds MSI parent domain over an existing parent host, maps each frame resource and SPI base from DT properties.
- Risks: uses global `odmis`, `odmis_bm`, `odmis_count`; allocation/free bookkeeping is per frame slot, and the error path incorrectly clears `odmin` rather than full `hwirq` index in the bitmap.
- Study notes: each hardware frame provides 8 MSI doorbells only; hwirq numbering is flattened as `frame * 8 + slot`.

## `sources/bpf-next/drivers/irqchip/irq-mvebu-pic.c`
- Purpose: Armada 7K/8K PIC, a per-CPU cascade controller with 32 local interrupts behind one percpu parent IRQ.
- Important symbols: `struct mvebu_pic`, `mvebu_pic_reset()`, chip ops `eoi/mask/unmask`, `mvebu_pic_handle_cascade_irq()`, `mvebu_pic_enable_percpu_irq()`, probe/remove.
- Dependencies/integration: platform driver, linear domain with percpu-devid IRQs, on_each_cpu setup to reset and enable the shared parent IRQ on every CPU.
- Risks: parent IRQ handling is percpu and requires symmetric enable/disable on all CPUs; domain uses simple onecell xlate with no trigger configuration; no explicit locking around MMIO mask/cause updates.
- Study notes: unlike MSI-oriented Marvell blocks, this is a classic per-CPU second-level PIC.

## `sources/bpf-next/drivers/irqchip/irq-mvebu-sei.c`
- Purpose: Marvell SEI controller exposing both wired AP interrupts and MSI-style CP interrupts on top of a common local cause/mask block.
- Important symbols: `struct mvebu_sei`, root `sei_domain`, AP and CP child domains, `mvebu_sei_ack/mask/unmask`, `mvebu_sei_cp_compose_msi_msg()`, `mvebu_sei_handle_cascade_irq()`, `mvebu_sei_reset()`.
- Dependencies/integration: platform driver with one top-level parent SPI cascade, root linear domain, AP hierarchical wired domain, CP MSI parent domain using `irq-msi-lib`.
- Risks: CP MSI allocator only supports single-vector allocations; AP range and CP range are SoC-capability data, so wrong match data breaks numbering; `irq_set_affinity` is stubbed to `-EINVAL` for root SEI IRQs.
- Study notes: root SEI domain models raw local status bits; AP and CP are just two consumers carved out of different hwirq ranges with different semantics.

## `sources/bpf-next/drivers/irqchip/irq-mxs.c`
- Purpose: Freescale/NXP MXS and Alphascale ASM9260 ICOLL interrupt collector support.
- Important symbols: `struct icoll_priv`, bit/register helpers `icoll_intr_bitshift()/icoll_intr_reg()`, chip ops for MXS vs ASM9260, `icoll_handle_irq()`, `icoll_of_init()`, `asm9260_of_init()`.
- Dependencies/integration: top-level exception handler via `set_handle_irq()`, linear domain, OF-only. ASM9260 variant uses different register layout and explicit “clear” registers.
- Risks: file uses global singleton `icoll_priv` and `icoll_domain`; `icoll_handle_irq()` trusts hardware `stat` directly as hwirq and immediately acks vector register; MXS reset vs ASM9260 manual init paths differ significantly.
- Study notes: ICOLL is priority-aware, but this code effectively assumes only level 0 priority is used.

## `sources/bpf-next/drivers/irqchip/irq-nvic.c`
- Purpose: ARMv7-M NVIC integration using generic chips and direct exception-vector dispatch.
- Important symbols: `nvic_handle_irq()`, `nvic_irq_domain_alloc()`, `nvic_of_init()`, register offsets `NVIC_ISER/ICER/IPR`.
- Dependencies/integration: OF-only init, linear domain sized from `ICTR`, generic-chip bank allocation, top-level exception handler from SCB `ICSR.VECTACTIVE`.
- Risks: only external IRQs are modeled (`VECTACTIVE - 16`); driver maps MMIO base from DT but also reads some SCB registers from fixed system addresses; last NVIC bank can be partial but generic-chip sizing is banked in 32s.
- Study notes: EOI is a no-op because ARMv7-M exception return performs completion; priority registers are zeroed globally during init.

## `sources/bpf-next/drivers/irqchip/irq-omap-intc.c`
- Purpose: OMAP2/3/AM33xx-style top-level interrupt controller, supporting both legacy and linear-domain setups depending on SoC compatibility.
- Important symbols: register helpers `intc_readl/writel`, context save/restore functions, `omap_ack_irq()`, `omap_irq_soft_reset()`, `omap_alloc_gc_of()/legacy()`, `omap_intc_handle_irq()`, `intc_of_init()`.
- Dependencies/integration: installs top-level exception handler, uses generic-chip for MIR banks, and has explicit legacy path because some old DMA code depends on legacy IRQ numbering.
- Risks: split legacy/OF behavior is compatibility-driven and nonuniform; spurious IRQ handling depends on re-acking controller state; saved MIR comment says MIRs are restored elsewhere, so local context restore is partial by design.
- Study notes: this file is half irqchip and half SoC power-management glue; understanding why OMAP2/3 still use legacy domains is important for downstream consumers.

## `sources/bpf-next/drivers/irqchip/irq-ompic.c`
- Purpose: OpenRISC multi-core IPI controller using shared memory-mapped control/status registers.
- Important symbols: register macros `OMPIC_CTRL/STAT`, `ompic_raise_softirq()`, `ompic_ipi_handler()`, `ompic_of_init()`, per-CPU `ops` bitmap.
- Dependencies/integration: OF-only, requests a percpu IRQ, installs SMP cross-call hook with `set_smp_cross_call()`, and relies on atomic `set_bit`/`xchg` ordering guarantees for message delivery.
- Risks: only one OMPIC instance supported; handler ignores status register contents beyond issuing ACK and drains only software-maintained pending bits; correctness depends on architecture-specific memory-barrier behavior documented in comments.
- Study notes: the hardware just provides a level interrupt nudge plus source/destination metadata; Linux uses its own per-CPU bitmap as the real queued IPI state.
