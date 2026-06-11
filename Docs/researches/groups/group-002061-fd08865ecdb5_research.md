## `sources/bpf-next/drivers/irqchip/irq-or1k-pic.c`
- Purpose: OpenRISC CPU-local PIC driver with three hardware behavior profiles: generic level, generic edge, and OR1200-specific level semantics.
- Important symbols: `struct or1k_pic_dev` bundles `irq_chip`, flow handler, and default flags; `or1k_pic_{mask,unmask,ack,mask_ack}` manipulate `SPR_PICMR/PICSR`; `or1k_pic_or1200_*` handles the OR1200 latch-clear quirk; `pic_get_irq()` scans pending bits with `ffs()`.
- Dependencies/config: uses OpenRISC SPR accessors `mfspr/mtspr`, Linux irqdomain APIs, OF matching via `IRQCHIP_DECLARE()`, and optional SMP path in `or1k_irq_flow_handler()`.
- Integration role: creates a 32-line root irqdomain, installs `set_handle_irq(or1k_pic_handle_irq)`, and dispatches hardware IRQs through `generic_handle_domain_irq(root_domain, irq)`.
- Risks: `root_domain` is global and assumes a single root PIC instance; `irq_domain_create_linear()` result is not checked; `or1k_pic_edge.flags` still uses `IRQ_LEVEL`, which is worth re-reading against kernel expectations; OR1200 clear-on-zero behavior is easy to regress.
- Study notes: the SMP wrapper is the main special case here because per-CPU/IPI distinction is unavailable at map time; compare this file with other CPU-local irqchips that defer handler choice until request time.

## `sources/bpf-next/drivers/irqchip/irq-orion.c`
- Purpose: Marvell Orion interrupt controller support for both the main SoC interrupt controller and the bridge/cascaded controller.
- Important symbols: `orion_handle_irq()` iterates generic chips and drains pending bits; `orion_irq_init()` sizes the domain from `of_address_count()` and allocates generic chips; `orion_bridge_irq_handler()` is a chained demux; `orion_bridge_irq_startup()` clears stale cause bits before unmask.
- Dependencies/config: heavily uses generic-chip helpers (`irq_alloc_domain_generic_chips`, `irq_gc_*` callbacks), OF resource parsing, chained parent IRQ mapping, and memory-mapped cause/mask registers.
- Integration role: main controller becomes the root exception handler via `set_handle_irq()`, while bridge instances sit below a parent IRQ via `irq_set_chained_handler_and_data()`.
- Risks: init paths use `panic()` for main controller failures but error returns for bridge failures, so behavior differs sharply; `request_mem_region()`/`ioremap()` are unmanaged early-init resources; cause registers are serviced by `__fls()`, so ordering is highest-bit-first.
- Study notes: useful example of when generic-chip infrastructure is a good fit: repeated 32-line banks with mostly identical mask/unmask semantics.

## `sources/bpf-next/drivers/irqchip/irq-owl-sirq.c`
- Purpose: Hierarchical driver for Actions Semi Owl SIRQ external interrupt block, converting SoC-specific external lines into parent GIC SPIs.
- Important symbols: `struct owl_sirq_params` abstracts shared-vs-separate EXTCTL layouts for S500/S700 vs S900; `owl_sirq_{read,write,clear_set}_extctl()` centralize register-field access; `owl_sirq_set_type()` rewrites unsupported low/falling requests into GIC-compatible high/rising parent types.
- Dependencies/config: depends on `FIELD_GET/FIELD_PREP`, raw spinlocks for shared register updates, OF interrupt parsing, and hierarchical irqdomain allocation with `irq_domain_alloc_irqs_parent()`.
- Integration role: each SIRQ line is a child interrupt domain entry whose parent is a GIC SPI named in DT; the driver also programs clock select and line enable/type bits locally.
- Risks: shared-register SoCs need correct field extraction/repacking or unrelated SIRQ lines get clobbered; `irq.args_count` is assumed to be 3 for parent interrupts; pending-bit clearing only happens for edge types, so type mismatches matter.
- Study notes: the driver is a clean reference for “local signal conversion + hierarchical parent remap” patterns, especially when parent hardware cannot represent all local trigger modes.

## `sources/bpf-next/drivers/irqchip/irq-pic32-evic.c`
- Purpose: PIC32 EVIC interrupt controller driver with separate level and edge chip types and DT-driven trigger selection.
- Important symbols: `struct evic_chip_data` caches per-hwirq types and DT-listed external IRQs; `pic32_irq_domain_xlate()` records trigger type from DT; `pic32_irq_domain_map()` selects alternate chip/handler for edge IRQs; `pic32_set_type_edge()` only allows edge polarity changes on designated external IRQs.
- Dependencies/config: relies on generic-chip domains, PIC32 `SET/CLR` register conventions from `platform_data/pic32.h`, optional MIPS dispatch via `plat_irq_dispatch()`, and DT property `microchip,external-irqs`.
- Integration role: becomes the default IRQ domain for PIC32, clears/masks hardware on map, sets default priority, and exposes board hook `board_bind_eic_interrupt`.
- Risks: trigger configuration is effectively DT-only because xlate stores the type before mapping; `irq_types` is sized by `NR_IRQS`, so architecture assumptions matter; only external IRQs support programmable rising/falling polarity.
- Study notes: important distinction is between EVIC “persistent/non-persistent” hardware behavior and Linux level/edge flow handlers; read the `irq_setup_alt_chip()` use closely.

## `sources/bpf-next/drivers/irqchip/irq-pruss-intc.c`
- Purpose: TI PRU-ICSS interrupt controller driver mapping PRUSS system events to channels and host interrupts, then to Linux IRQs.
- Important symbols: `struct pruss_intc` tracks mapping/reference counts for `event_channel` and `channel_host`; `pruss_intc_map()/unmap()` program CMR/HMR plus enable/clear registers; `pruss_intc_validate_mapping()` enforces stable event→channel→host assignments; `pruss_intc_irq_handler()` drains HIPIR for each chained host interrupt.
- Dependencies/config: platform driver, OF match data for SoC limits, linear irqdomain, chained parent IRQs, module refcount hooks via `irq_request_resources`/`irq_release_resources`.
- Integration role: child clients describe `<sys_event channel host>` in their interrupt spec; this driver validates and materializes the hardware routing, then demuxes host IRQs back into per-event Linux IRQs.
- Risks: mapping state is mutable and reference-counted, so mismatched client specs can yield `-EBUSY`; `unmap` assumes bookkeeping symmetry; manual ACK path in chained handler is a fallback for unmapped pending system events.
- Study notes: this file is more than a simple mask/unmask irqchip; it is also a resource allocator for the PRUSS routing fabric.

## `sources/bpf-next/drivers/irqchip/irq-qcom-mpm.c`
- Purpose: Qualcomm MPM wakeup controller driver, programming a vMPM shadow register block and bridging wakeup pins to a parent interrupt domain.
- Important symbols: `struct qcom_mpm_priv` holds register mapping, mailbox channel, pin→GIC map, irqdomain, and a generic PM domain; `qcom_mpm_set_type()` updates rising/falling/polarity bitmaps and normalizes parent trigger type; `qcom_mpm_handler()` replays pending wakeup state after resume; `mpm_pd_power_off()` flushes status and notifies RPM via mailbox.
- Dependencies/config: mailbox, genpd, hierarchical irqdomain, DT properties `qcom,mpm-pin-count`, `qcom,mpm-pin-map`, optional `qcom,rpm-msg-ram`, and parent wakeup domain support.
- Integration role: child wake IRQs are mapped by MPM pin number, optionally attached to parent GIC hwirqs, and synchronized with RPM when AP power collapses.
- Risks: duplicate GIC hwirq mappings are only warned and left sparse in `maps`; `qcom_mpm_handler()` assumes resolved mappings exist for pending pins; parent type collapses edge-both to rising and any level to high, matching MPM/GIC limitations.
- Study notes: the interesting part is ownership transfer of vMPM state to firmware/RPM, not just irqdomain plumbing.

## `sources/bpf-next/drivers/irqchip/irq-rda-intc.c`
- Purpose: Simple root interrupt controller for RDA8810PL with 32 level-triggered lines.
- Important symbols: `rda_handle_irq()` reads `FINALSTATUS` and dispatches highest pending bits; `rda_intc_mask_irq()`/`unmask_irq()` write dedicated set/clear mask registers; `rda_intc_set_type()` accepts only high/low level trigger flags.
- Dependencies/config: early OF init, one linear domain, ARM exception handler installation through `set_handle_irq()`.
- Integration role: requests/maps controller MMIO, masks all sources at boot, creates a 32-line root domain, and dispatches directly from CPU exception entry.
- Risks: no edge-trigger support at all; global `rda_intc_base` and `rda_irq_domain` imply a single instance; failure handling is minimal once the root domain is installed.
- Study notes: this is a compact example of a root irqchip without generic-chip helpers.

## `sources/bpf-next/drivers/irqchip/irq-realtek-rtl.c`
- Purpose: Realtek cascaded interrupt controller driver that routes up to 32 SoC interrupt inputs onto a parent IRQ output.
- Important symbols: `write_irr()` handles the unusual inverted IRR register packing; `realtek_ictl_{mask,unmask}_irq()` serialize GIMR updates; `intc_map()` routes each mapped input to output line 0 by writing IRR value `1`; `realtek_irq_dispatch()` demuxes pending GISR bits under a chained parent IRQ.
- Dependencies/config: raw spinlock, OF ioremap, onecell irqdomain translation, optional fallback to MIPS CPU IRQ2 when DT has no parent interrupt.
- Integration role: clears all routing on init, creates a 32-line linear domain, and installs itself as a cascaded controller under a parent IRQ.
- Risks: routing policy is hardcoded to output line 0 for every mapped interrupt; driver assumes all known hardware uses the deprecated no-parent case with CPU IRQ2; only level handling is wired up.
- Study notes: the IRR encoding comment is essential; without it the `IRR_OFFSET/IRR_SHIFT` math looks backwards.

## `sources/bpf-next/drivers/irqchip/irq-renesas-intc-irqpin.c`
- Purpose: Renesas external IRQ pin driver supporting up to 8 inputs, optional shared parent IRQs, per-pin sense programming, and wake handling.
- Important symbols: `struct intc_irqpin_priv` stores per-register accessors, per-pin metadata, and runtime mode flags; `intc_irqpin_read_modify_write()` serializes shared register updates; `intc_irqpin_irq_handler()`/`shared_irq_handler()` demux SOURCE bits; `intc_irqpin_irq_set_type()` maps Linux trigger types through `intc_irqpin_sense`.
- Dependencies/config: platform resources for multiple register banks, optional `sense-bitfield-width` and `control-parent` DT properties, runtime PM, simple irqdomain, and per-SoC config for IRLM mode.
- Integration role: sits below already-routed low-level IRQs, programs pin sense/mask/priority registers, then exposes a child irqdomain of logical external IRQs.
- Risks: behavior changes significantly between individual and shared parent IRQ modes; `control-parent` force-masks the upstream controller and assumes 1:1 non-shared mapping; register widths may be 8 or 32 bits, so wrong resources would corrupt bit numbering.
- Study notes: good file to study demux design tradeoffs when hardware can present either one IRQ per pin or many pins over one shared parent.

## `sources/bpf-next/drivers/irqchip/irq-renesas-irqc.c`
- Purpose: Renesas IRQC driver for a bank of external interrupts, each backed by its own requested parent IRQ.
- Important symbols: `irqc_irq_set_type()` writes sensing bits into `IRQC_CONFIG(n)` using `irqc_sense`; `irqc_irq_handler()` checks and clears `DETECT_STATUS` before dispatch; `irq_alloc_domain_generic_chips()` is used for the enable/disable path.
- Dependencies/config: platform driver, runtime PM, generic-chip domain, per-IRQ parent interrupts via `platform_get_irq_optional()`.
- Integration role: maps hardware IRQ lines to a linear child domain, programs type/wake behavior locally, and services each line from its requested upstream IRQ.
- Risks: edge modes are marked “Synchronous” only in comments; there is no special handling for asynchronous edge registers shown in the register block; the driver assumes a single generic-chip bank covering `number_of_irqs`.
- Study notes: compared with `irq-renesas-intc-irqpin.c`, this is the simpler “one parent IRQ per line” variant with fewer mode combinations.

## `sources/bpf-next/drivers/irqchip/irq-renesas-rza1.c`
- Purpose: Hierarchical Renesas RZ/A1 IRQC driver translating 8 local IRQ lines into parent GIC interrupts defined by `interrupt-map`.
- Important symbols: `rza1_irqc_eoi()` conditionally clears `IRQRR`; `rza1_irqc_set_type()` programs 2-bit sense fields in `ICR1`; `rza1_irqc_parse_map()` walks `interrupt-map` entries and caches parent arguments per local line; `rza1_irqc_alloc()` forwards allocation to the parent domain using the cached spec.
- Dependencies/config: OF `interrupt-map` parsing helpers, hierarchical irqdomain, parent GIC SPI wiring, local MMIO sense/pending registers.
- Integration role: acts as a thin local trigger/pending block in front of GIC interrupts, with the actual parent mapping fully supplied by DT.
- Risks: probe fails if `interrupt-map` ordering does not exactly match local IRQ indices; `map[hwirq]` is assumed populated for every alloc; EOI clears only when the request register bit is still set.
- Study notes: this is a good reference for controllers whose parent routing is described entirely by `interrupt-map` rather than computed in-driver.

## `sources/bpf-next/drivers/irqchip/irq-renesas-rzg2l.c`
- Purpose: Renesas RZ/G2L/RZ/Five IRQC driver covering NMI, dedicated IRQ pins, and TINT GPIO-backed interrupts, including shared-line multiplexing on some variants.
- Important symbols: `struct rzg2l_hw_info` describes variant geometry and optional TINT lookup table; separate chips exist for NMI/IRQ/TINT and for RZ/Five-specific local mask registers; `rzg2l_irqc_shared_irq_alloc()/free()` manage shared IRQ/TINT slots via `INTTSEL`; syscore suspend/resume caches `NITSR/IITSR/INTTSEL/TITSR`.
- Dependencies/config: hierarchical irqdomain, runtime PM, reset control, syscore restore, parent interrupt specs parsed from the DT `interrupts` property, optional GPIOINT→TINT lookup table.
- Integration role: local controller normalizes edge/level behavior, selects GPIO TINT sources in `TSSR`, and forwards each logical IRQ to a parent interrupt described by cached `fwspec[]`.
- Risks: global singleton `rzg2l_irqc_data` means one active controller instance is assumed; TINT hwirq encoding packs GPIOINT in upper bits of the fwspec cell and must match child drivers; shared IRQ bookkeeping errors would misroute interrupts.
- Study notes: this driver is the richest Renesas example here; separate the problem into three parts: local type registers, shared-slot arbitration, and hierarchical parent forwarding.

## `sources/bpf-next/drivers/irqchip/irq-renesas-rzt2h.c`
- Purpose: Renesas RZ/T2H ICU hierarchical irqchip handling multiple interrupt classes across non-secure and secure register spaces, plus exported DMA request routing.
- Important symbols: `rzt2h_icu_register_dma_req()` programs `DMACn_RSSELi`; `rzt2h_icu_irq_to_offset()` maps logical IRQ numbers to NS vs S register bases; `rzt2h_icu_irq_set_type()` programs `PORTNF_MD`; `rzt2h_icu_set_type()` restricts non-IRQ/SEI sources to rising-edge only.
- Dependencies/config: two MMIO resources (`base_ns`, `base_s`), hierarchical irqdomain with cached parent `fwspec[]`, runtime PM, raw spinlock for shared register writes.
- Integration role: forwards every ICU source to a parent interrupt described in DT while locally programming selectable IRQn/SEI trigger modes; also exposes DMA request selection API to other drivers.
- Risks: register-space split is encoded in hwirq ranges, so range mistakes will program the wrong base; exported DMA API assumes the ICU platform device stays alive and accessible; non-IRQ sources silently reject anything except rising edge.
- Study notes: the main thing to remember is that “IRQ type” here refers to several disjoint source groups with different configurability.

## `sources/bpf-next/drivers/irqchip/irq-renesas-rzv2h.c`
- Purpose: Renesas RZ/V2H(P)/RZV2N ICU driver for NMI, IRQ, TINT, software CA55 interrupts, and error interrupt handling, plus DMA request registration.
- Important symbols: `rzv2h_tint_set_type()` programs both TSSR source select and TITSR trigger mode with variant-specific field widths and optional TSSEL LUT; `rzv2h_icu_swint_set_irqchip_state()` and `rzv2h_icu_swpe_set_irqchip_state()` synthesize software interrupts; `rzv2h_icu_error_irq()` drains bus/ECC/IP error status blocks; syscore save/restore caches only type-related registers.
- Dependencies/config: hierarchical irqdomain, runtime PM, reset control, variant `rzv2h_hw_info`, optional `CONFIG_GENERIC_IRQ_INJECTION`, parent interrupts parsed into `fwspec[]`.
- Integration role: this is both an irqchip and a service block: it handles normal external interrupts, GPIO-derived TINTs, software interrupt injection for CA55, pseudo error generation, and exported DMA route programming.
- Risks: global singleton `rzv2h_icu_data` again implies single-instance assumptions; TINT hwirq encoding packs source index in upper bits; setup creates internal IRQ mappings and requests handlers during probe, so probe-order/runtime failures affect built-in maintenance interrupts too.
- Study notes: split analysis by source class. The error and software-interrupt paths are distinct from the ordinary external IRQ/TINT flow.

## `sources/bpf-next/drivers/irqchip/irq-riscv-aplic-direct.c`
- Purpose: RISC-V APLIC direct-mode backend, delivering APLIC interrupts directly to per-hart IDC files instead of forwarding as MSIs.
- Important symbols: `struct aplic_direct` wraps common `aplic_priv` plus irqdomain and target CPU mask; `aplic_direct_set_affinity()` rewrites APLIC target registers with IDC hart index; `aplic_direct_handle_irq()` loops over `CLAIMI`; `aplic_idc_set_delivery()` manages IDC threshold/delivery bits.
- Dependencies/config: shared helpers from `irq-riscv-aplic-main.h`, per-CPU `aplic_idc`, parent external interrupt from `riscv-intc`, CPU hotplug callbacks, and OF/ACPI hart parsing.
- Integration role: after `aplic_setup_priv()`, it associates each IDC with a CPU/hart, installs a chained handler on the parent external interrupt, initializes APLIC global state, and creates a linear irqdomain for APLIC sources.
- Risks: only CPUs with valid IDC parent wiring enter `lmask`; affinity falls back within that mask only; setup partly succeeds even if some IDCs are missing; direct mode depends on a single shared `aplic_direct_parent_irq`.
- Study notes: this file is the “delivery backend” for the APLIC core; compare with the MSI backend to see which logic is shared vs mode-specific.

## `sources/bpf-next/drivers/irqchip/irq-riscv-aplic-main.c`
- Purpose: Common APLIC core: hardware init, type programming, suspend/resume state save/restore, PM-domain integration, and mode selection between direct and MSI.
- Important symbols: `aplic_restore_states()` restores `DOMAINCFG`, optional MSI config, `SOURCECFG`, `TARGET`, and enable state; `aplic_irq_set_type()` writes source mode into `SOURCECFG`; `aplic_setup_priv()` parses firmware data, counts sources/IDCs, resets hardware, and registers PM handling; `aplic_probe()` chooses direct vs MSI mode.
- Dependencies/config: OF/ACPI source counting, syscore ops, generic PM domain notifiers, runtime PM, mode-specific setup functions.
- Integration role: every APLIC instance passes through this layer before either `aplic_direct_setup()` or `aplic_msi_setup()`, so it owns shared state and persistence logic.
- Risks: restore ordering is important because target/enable bits are meaningless while a source is inactive; APLIC source IDs are 1-based, so loops mix `0..nr_irqs-1` and `1..nr_irqs` carefully; PM notifier path only attaches for OF devices with a PM domain.
- Study notes: this is the best file to read first for APLIC overall behavior; the other APLIC files mostly specialize delivery and irqdomain semantics.

## `sources/bpf-next/drivers/irqchip/irq-riscv-aplic-main.h`
- Purpose: Shared APLIC private data and common helper prototypes for direct/MSI backends.
- Important symbols: `struct aplic_priv` is the central per-instance state; `struct aplic_saved_regs`/`struct aplic_src_ctrl` define persisted register snapshots; `struct aplic_msicfg` captures outgoing MSI address layout details.
- Dependencies/config: depends on generic device/irqdomain/fwnode headers and optionally `CONFIG_RISCV_APLIC_MSI` for `aplic_msi_setup()`.
- Integration role: establishes the boundary between mode-independent core logic and backend-specific code.
- Risks: saved source array size is `(nr_irqs + 1)` in callers because enable bits are saved in 32-source chunks including the terminal partial chunk.
- Study notes: useful as a map of what state is shared across APLIC files.

## `sources/bpf-next/drivers/irqchip/irq-riscv-aplic-msi.c`
- Purpose: RISC-V APLIC MSI-mode backend, forwarding wired interrupt sources into IMSIC MSIs.
- Important symbols: `aplic_msi_irq_retrigger_level()` implements the AIA-required `SETIPNUM_LE` retrigger for level interrupts; `aplic_msi_write_msg()` translates Linux MSI messages into APLIC `TARGET` register fields; `aplic_msi_setup()` derives `LHXS/LHXW/HHXW/HHXS/base_ppn` from global IMSIC config and creates a device MSI domain.
- Dependencies/config: IMSIC global config APIs, MSI domain template helpers, parent device MSI domain availability, OF/ACPI MSI-domain configuration, common APLIC core helpers.
- Integration role: turns an APLIC device into a wired-to-MSI interrupt controller whose downstream Linux IRQs are serviced through IMSIC.
- Risks: address decoding in `aplic_msi_write_msg()` assumes the parent MSI controller is IMSIC; level-triggered semantics depend on correct retrigger-on-EOI behavior; zero MSI messages simply clear routing by writing `0` to target.
- Study notes: the most non-obvious part is how IMSIC MSI address fields are reverse-decoded back into APLIC hart/guest indexes.

## `sources/bpf-next/drivers/irqchip/irq-riscv-imsic-early.c`
- Purpose: Early boot setup for RISC-V IMSIC local interrupt delivery and optional IPI multiplexing, before the later platform MSI domain probe.
- Important symbols: `imsic_noipi` early param disables IMSIC-based IPIs; `imsic_handle_irq()` drains `CSR_TOPEI`, handles the reserved IPI ID, and dispatches mapped Linux IRQs; `imsic_starting_cpu()` enables parent external IRQ and local delivery; `imsic_early_probe()` attaches the chained parent handler and CPU hotplug hooks.
- Dependencies/config: early DT/ACPI declarations, CPU PM notifier, per-CPU state from `imsic_setup_state()`, parent external IRQ from `riscv-intc`, optional SMP IPI mux.
- Integration role: provides local interrupt-file bring-up and IPI functionality before the full MSI irqdomain exists.
- Risks: MSI platform setup can fail later while early IPI support still works, so functionality is intentionally split; `imsic_parent_irq` is single-instance global; TOPEI local IDs greater than `nr_ids` are only warned and skipped.
- Study notes: keep the split in mind: early file handles local delivery/IPIs, later platform file handles MSI domains.

## `sources/bpf-next/drivers/irqchip/irq-riscv-imsic-platform.c`
- Purpose: Platform/MSI-domain side of IMSIC, allocating per-CPU vectors, composing MSI messages, and handling affinity/move operations.
- Important symbols: `imsic_vector_alloc/free()` are consumed through this layer; `imsic_irq_set_affinity()` performs two-step moves for non-atomic MSI updates; `imsic_irq_domain_alloc()` assigns a vector and binds it to `handle_edge_irq`; `imsic_msi_parent_ops` integrates IMSIC as a parent MSI domain.
- Dependencies/config: MSI lib helpers, PCI/platform MSI integration, vector state helpers from `irq-riscv-imsic-state.h`, SMP-aware affinity rules.
- Integration role: creates the base MSI parent irqdomain that downstream MSI users or APLIC-MSI attach to.
- Risks: move logic is subtle and relies on later cleanup/synchronization in the state layer; multi-MSI allocation is explicitly unsupported; deferred move requirements depend on downstream irqchip flags.
- Study notes: this file explains why IMSIC needs a custom vector allocator instead of simple one-vector-per-IRQ bookkeeping.

## `sources/bpf-next/drivers/irqchip/irq-riscv-imsic-state.c`
- Purpose: Core IMSIC state management: global config parsing, per-CPU vector tables, CSR access, dirty-state synchronization, vector moves, and MMIO layout discovery.
- Important symbols: global `imsic`; CSR helpers `imsic_csr_{read,write,set,clear}`; `__imsic_local_sync()` is the heart of enable/move propagation; `imsic_setup_state()` parses DT/ACPI, maps MMIO windows, builds per-CPU local configs, and initializes the irq-matrix allocator.
- Dependencies/config: RISC-V AIA CSR support, DT/ACPI firmware parsing, per-CPU data, timers for deferred sync, irq matrix allocator, optional SMP move handling.
- Integration role: everything else in the IMSIC stack depends on this file’s discovered topology and vector bookkeeping.
- Risks: only one IMSIC instance is supported; MMIO hole handling is manual and easy to misread; vector move synchronization must preserve pending interrupts across CPU migration, so `move_next/move_prev` handling is delicate.
- Study notes: if you need to understand IMSIC correctness, study `__imsic_local_sync()` and `imsic_setup_state()` first.

## `sources/bpf-next/drivers/irqchip/irq-riscv-imsic-state.h`
- Purpose: Shared IMSIC state declarations for early/platform code.
- Important symbols: `struct imsic_vector`, `struct imsic_local_priv`, `struct imsic_priv`; constants `IMSIC_IPI_ID` and `IMSIC_NR_IPI`; exported helpers for vector enable/move/sync and global setup.
- Dependencies/config: includes `riscv-imsic.h`, irqdomain, fwnode, and timer interfaces.
- Integration role: formalizes the cross-file contract for vector lifecycle and per-CPU synchronization.
- Risks: `imsic_vector_get_move()` exposes `move_prev`, so callers need to know which side of a move they are inspecting.
- Study notes: the header is small but clarifies the ownership model: global config + per-CPU local vector tables + matrix allocator.

## `sources/bpf-next/drivers/irqchip/irq-riscv-intc.c`
- Purpose: Root RISC-V local interrupt controller for per-hart interrupts, with DT and ACPI initialization and optional Andes custom local interrupt range.
- Important symbols: `riscv_intc_irq()` dispatches `regs->cause`; `riscv_intc_aia_irq()` drains `CSR_TOPI` when AIA is available; `riscv_intc_irq_mask/unmask()` manipulate `CSR_IE/IEH`; `riscv_intc_domain_alloc()` validates standard vs custom hwirq ranges.
- Dependencies/config: root irqdomain, `set_handle_irq()`, RISC-V ISA AIA detection, Andes CSR support, ACPI MADT RINTC helpers and exported lookup functions for APLIC/IMSIC.
- Integration role: this is the parent local interrupt domain that chained controllers like IMSIC and APLIC direct mode attach to via `RV_IRQ_EXT`.
- Risks: only the boot CPU’s INTC node actually creates the domain; non-boot CPU nodes are merely marked initialized; custom Andes interrupts start at `ANDES_SLI_CAUSE_BASE`, so masking rules differ above that threshold.
- Study notes: on AIA systems the root handler switches from `cause` decoding to `TOPI` draining, which changes how local interrupts are consumed.

## `sources/bpf-next/drivers/irqchip/irq-riscv-rpmi-sysmsi.c`
- Purpose: RPMI-backed system-MSI controller for RISC-V, exposing firmware-managed system MSIs as a Linux MSI irqdomain.
- Important symbols: mailbox request/response structs for `GET_ATTRIBUTES`, `SET_MSI_STATE`, and `SET_MSI_TARGET`; `rpmi_sysmsi_irq_mask/unmask()` toggle firmware enable state around parent masking; `rpmi_sysmsi_write_msg()` forwards Linux MSI target updates to firmware; `rpmi_sysmsi_probe()` derives IRQ count and optional ACPI GSI base.
- Dependencies/config: RPMI mailbox transport, MSI domain template helpers, OF or ACPI platform device enumeration, optional IMSIC MSI domain discovery for ACPI.
- Integration role: acts as a firmware-mediated bridge from Linux MSI consumers to a system-MSI service rather than directly programming interrupt-controller registers.
- Risks: transport failures during mask/unmask/write only warn, so software/hardware state can diverge; zero MSI messages are ignored rather than actively unrouted; ACPI path may update GSI ranges dynamically if firmware count differs.
- Study notes: this file is a good example of irqdomain creation where the real hardware programming boundary is mailbox RPC, not MMIO.

## `sources/bpf-next/drivers/irqchip/irq-sa11x0.c`
- Purpose: SA11x0 root interrupt controller with simple mask/unmask handling and syscore suspend/resume save/restore.
- Important symbols: `sa1100_mask_irq()`/`unmask_irq()` update `ICMR`; `sa1100_set_wake()` delegates to `sa11x0_sc_set_wake()`; `sa1100_handle_irq()` loops on `ICIP & ICMR` and dispatches the first set bit; `sa1100irq_suspend()/resume()` cache `ICMR/ICLR/ICCR`.
- Dependencies/config: root exception handler installation, simple irqdomain, syscore ops, SA11x0-specific wakeup support.
- Integration role: early non-DT init maps controller registers, disables/modes all IRQs, creates a 32-line domain, and becomes the CPU’s root IRQ handler.
- Risks: ACK is implemented as mask for normal interrupts because only GPIOs need explicit clearing elsewhere; suspend masks GPIO-based interrupts by keeping only upper bits in `ICMR`; this path is non-DT and globally singleton.
- Study notes: the file is intentionally minimal; the suspend behavior is the main hardware-specific wrinkle.
