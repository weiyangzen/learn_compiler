## `sources/bpf-next/drivers/iommu/tegra-smmu.c`
- Purpose: Tegra memory-controller-backed SMMU driver implementing Linux IOMMU domain allocation, attach/detach, 4K page-table mapping, TLB/PTC maintenance, probe/remove, and debugfs visibility.
- Important symbols: `struct tegra_smmu`, `struct tegra_smmu_as`, `struct tegra_pd`/`tegra_pt`; register macros like `SMMU_CONFIG`, `SMMU_TLB_*`, `SMMU_PTC_*`; paging helpers `iova_pd_index()`, `iova_pt_index()`, `tegra_smmu_set_pde()`, `tegra_smmu_set_pte()`.
- Dependencies/integration: uses generic IOMMU core (`iommu_device_register`, domain ops, groups, fwspec), Tegra MC metadata (`tegra_mc`, `tegra_mc_client`, SWGROUP tables from SoC descriptors), DMA mapping APIs for page tables, DT `iommus` parsing, and optional `debugfs`.
- Behavior notes: ASIDs are bitmap-managed; attach walks all firmware IDs, prepares the address space, then enables each SWGROUP/client bit. Mapping is a software-managed two-level 1024x1024 page table with per-PDE refcounts and explicit cache/TLB/PTC flushes.
- Risks/study notes: `tegra_smmu_domain_free()` has a visible `TODO` and does not free page directory/page tables; default domain is forced to identity despite paging support; address-space setup rejects DMA addresses outside `pfn_mask`; concurrency relies on `smmu->lock` plus per-domain spinlock, so map/unmap lifetime is worth studying.

## `sources/bpf-next/drivers/iommu/virtio-iommu.c`
- Purpose: Virtio IOMMU transport driver that exposes a Linux IOMMU implementation backed by virtqueue request/event protocols and an in-kernel interval tree of mappings.
- Important symbols: `struct viommu_dev`, `viommu_domain`, `viommu_endpoint`, `viommu_mapping`; request path `__viommu_add_req()`, `viommu_send_req_sync()`, `viommu_sync_req()`; mapping tree helpers `viommu_add_mapping()`, `viommu_del_mappings()`, `viommu_replay_mappings()`.
- Dependencies/integration: depends on virtio feature bits/config from `uapi/linux/virtio_iommu.h`, generic IOMMU core, `interval_tree`, MSI reserved-region helpers, DT `of_xlate`, and virtqueue event handling for faults.
- Behavior notes: mappings are tracked locally even when detached so they can be replayed on later reattach; identity domains either use device bypass (`VIRTIO_IOMMU_F_BYPASS_CONFIG`) or synthesize identity mappings while skipping reserved regions; requests can be queued asynchronously and flushed through `iotlb_sync`.
- Risks/study notes: local mapping tree is authoritative for `iova_to_phys()` and detach/reattach replay, so divergence from device state is the main correctness concern; `UNMAP` intentionally cannot split an existing MAP-created interval; request completion is polled from the virtqueue under a spinlock, so stack-backed writeback buffers would be unsafe outside the documented locking discipline.

## `sources/bpf-next/drivers/ipack/Kconfig`
- Purpose: top-level Kconfig entry for IndustryPack bus support.
- Important symbols/config: `menuconfig IPACK_BUS`, `depends on HAS_IOMEM`, then conditional inclusion of carrier and device sub-Kconfigs.
- Dependencies/integration: gates all IndustryPack carrier/device objects in this subtree.
- Study notes: this is a pure feature switch; the help text clarifies the model of carrier boards hosting IndustryPack modules.

## `sources/bpf-next/drivers/ipack/Makefile`
- Purpose: build wiring for the IndustryPack core and subdirectories.
- Important symbols/config: `obj-$(CONFIG_IPACK_BUS) += ipack.o`, plus unconditional descent into `devices/` and `carriers/`.
- Dependencies/integration: actual object inclusion in subdirs is still controlled by their own `CONFIG_*` entries.
- Study notes: directory descent is unconditional, but object emission remains Kconfig-driven.

## `sources/bpf-next/drivers/ipack/carriers/Kconfig`
- Purpose: Kconfig entry for the TEWS TPCI-200 carrier driver.
- Important symbols/config: `config BOARD_TPCI200`, `depends on IPACK_BUS` and `PCI`.
- Dependencies/integration: enables `tpci200.o` carrier support underneath the IPACK framework.
- Study notes: no hidden selects; carrier support is opt-in.

## `sources/bpf-next/drivers/ipack/carriers/Makefile`
- Purpose: build rule for IndustryPack carrier drivers.
- Important symbols/config: `obj-$(CONFIG_BOARD_TPCI200) += tpci200.o`.
- Dependencies/integration: directly binds the TPCI-200 implementation to its Kconfig symbol.
- Study notes: single-driver subdir in this subset.

## `sources/bpf-next/drivers/ipack/carriers/tpci200.c`
- Purpose: PCI carrier driver for the TEWS TPCI-200, exposing four IndustryPack slots, slot IRQ routing, slot clock/error/timeout control, and registration with the IPACK core.
- Important symbols: `tpci200_register()` / `tpci200_unregister()`, `tpci200_request_irq()` / `tpci200_free_irq()`, `tpci200_interrupt()`, `tpci200_create_device()`, `tpci200_pci_probe()` / `tpci200_pci_remove()`, and `tpci200_bus_ops`.
- Dependencies/integration: uses PCI BAR/resource management, MMIO register access defined in `tpci200.h`, registers an `ipack_bus_device`, and creates `ipack_device` children for each slot with per-space physical regions.
- Behavior notes: slot IRQ handlers are per-slot RCU-protected callbacks; PCI config-space mapping is also used to set PLX big-endian behavior for module access; the carrier publishes bus ops used later by device drivers like `ipoctal`.
- Risks/study notes: probe does not check return values from `tpci200_create_device()` per slot; IRQ registration assumes device-side interrupt vector programming is already done; multiple resource teardown paths are manual and worth tracing when auditing failures.

## `sources/bpf-next/drivers/ipack/carriers/tpci200.h`
- Purpose: hardware description header for TPCI-200 carrier registers, BAR layout, slot constants, and driver-private structs.
- Important symbols: BAR indices, register bitfields (`TPCI200_INT0_EN`, `TPCI200_CLK32`, timeout/error masks), `struct tpci200_regs`, `slot_irq`, `tpci200_infos`, `tpci200_board`.
- Dependencies/integration: consumed by `tpci200.c` and bridges PCI hardware concepts to the generic `linux/ipack.h` API.
- Study notes: comments document mixed-endian concerns and per-slot control/status semantics; `mod_mem[IPACK_SPACE_COUNT]` is the key carrier-to-device address handoff.

## `sources/bpf-next/drivers/ipack/devices/Kconfig`
- Purpose: Kconfig entry for the IP-OCTAL serial device driver.
- Important symbols/config: `config SERIAL_IPOCTAL`, depends on `IPACK_BUS && TTY`.
- Dependencies/integration: enables IndustryPack serial support layered on the IPACK bus core.
- Study notes: device support is independent of any specific carrier as long as the carrier exposes IPACK slots.

## `sources/bpf-next/drivers/ipack/devices/Makefile`
- Purpose: build rule for IndustryPack device drivers.
- Important symbols/config: `obj-$(CONFIG_SERIAL_IPOCTAL) += ipoctal.o`.
- Dependencies/integration: ties the serial driver object to its Kconfig symbol.
- Study notes: single device driver in this subset.

## `sources/bpf-next/drivers/ipack/devices/ipoctal.c`
- Purpose: TTY/serial driver for SBS IP-OCTAL 232/422/485 boards, managing 8 SCC2698-backed channels on an IPACK slot.
- Important symbols: `struct ipoctal`, `ipoctal_channel`; setup path `ipoctal_inst_slot()`; RX/TX interrupt handlers `ipoctal_irq_rx()`, `ipoctal_irq_tx()`, `ipoctal_irq_channel()`; TTY ops such as `ipoctal_write_tty()`, `ipoctal_set_termios()`, `ipoctal_open()`/`close()`.
- Dependencies/integration: consumes `ipack_device` regions from the carrier, uses carrier `request_irq/free_irq`, registers a dynamic `tty_driver`, and programs SCC2698 registers/macros from `scc2698.h`.
- Behavior notes: each channel has a `tty_port` and ring-buffer-like transmit state backed by `tty_port.xmit_buf`; RS-485 half-duplex is handled explicitly by toggling RX/RTSN around transmit; probe maps IO/INT/MEM8 spaces and initializes all channel/block registers.
- Risks/study notes: transmit buffering is homegrown around `pointer_read/pointer_write/nb_bytes`; `ipoctal_irq_rx()` updates error statistics and flip buffers but visible code does not increment `stats.rx`; some per-channel setup failures are tolerated and leave partial registration, so cleanup paths matter.

## `sources/bpf-next/drivers/ipack/devices/ipoctal.h`
- Purpose: small shared header for IP-OCTAL channel counts and statistics.
- Important symbols: `NR_CHANNELS`, `IPOCTAL_MAX_BOARDS`, `MAX_DEVICES`, `struct ipoctal_stats`.
- Dependencies/integration: used by `ipoctal.c` for bookkeeping and sizing.
- Study notes: stats structure is software-only state; hardware register layout lives separately in `scc2698.h`.

## `sources/bpf-next/drivers/ipack/devices/scc2698.h`
- Purpose: register layout and bit definitions for the SCC2698 UART blocks used by IP-OCTAL boards.
- Important symbols: `union scc2698_channel`, `union scc2698_block`, plus exhaustive MR/CR/SR/ACR/CSR/IMR/ISR/OPCR bit macros.
- Dependencies/integration: `ipoctal.c` uses these unions/macros to program per-channel mode, clocks, interrupt masks, and status handling.
- Study notes: the unions encode separate read/write register views at the same offsets, matching the device’s split semantics.

## `sources/bpf-next/drivers/ipack/ipack.c`
- Purpose: IndustryPack bus core implementing bus registration, driver matching, device lifetime, ID-ROM parsing, modalias/sysfs exposure, and CRC validation.
- Important symbols: `ipack_bus_type`, `ipack_bus_register()` / `ipack_bus_unregister()`, `ipack_driver_register()`, `ipack_device_init()` / `add()` / `del()`, `ipack_device_read_id()`, `ipack_parse_id1()` / `ipack_parse_id2()`.
- Dependencies/integration: relies on `linux/ipack.h`, generic device/driver core, IDA for bus numbering, and carrier-provided bus ops (`set_clockrate`, `reset_timeout`) to safely read module ID PROMs.
- Behavior notes: detects two ID formats, copies the full PROM, computes its own CRCs, exports modalias strings, and optionally switches devices to 32 MHz if their ID flags permit it.
- Risks/study notes: `modalias_show()` emits `ipac:` while uevent emits `ipack:`; CRC/parsing logic is central to device-driver binding correctness; device release frees `dev->id` then delegates to carrier/device-specific release.

## `sources/bpf-next/drivers/irqchip/Kconfig`
- Purpose: central Kconfig menu for irqchip drivers and related helper symbols.
- Important symbols/config: foundational switches like `IRQCHIP`, `IRQ_MSI_LIB`, GIC feature symbols, and many SoC/controller-specific booleans/tristates with dependency/select relationships.
- Dependencies/integration: drives which irqchip objects in `drivers/irqchip/Makefile` build, and also selects core IRQ/MSI infrastructure needed by those drivers.
- Study notes: this file is configuration topology more than implementation; useful for seeing which controllers imply hierarchy/MSI support.

## `sources/bpf-next/drivers/irqchip/Makefile`
- Purpose: build dispatch for the irqchip subsystem.
- Important symbols/config: `obj-$(CONFIG_IRQCHIP) += irqchip.o` plus a long config-to-object map for each controller/feature.
- Dependencies/integration: mirrors the Kconfig menu and shows multi-object implementations like GIC v3/v5 and Loongson families.
- Study notes: valuable for locating related source files and understanding which helper objects are shared across variants.

## `sources/bpf-next/drivers/irqchip/alphascale_asm9260-icoll.h`
- Purpose: register and bitfield header for the ASM9260 interrupt collector.
- Important symbols: register offsets like `ASM9260_HW_ICOLL_VECTOR`, `LEVELACK`, `CTRL`, `INTERRUPTn`, `VBASE`, and bit helpers such as `ASM9260_BM_CTRL_ARM_RSE_MODE`, `ASM9260_BM_INT_ENABLE`.
- Dependencies/integration: ABI/tooling-relevant hardware contract for any ASM9260 icoll driver; this file alone does not implement behavior.
- Study notes: comments are detailed and explain unusual register aliasing modes (`set/clr/toggle`) and interrupt in-service semantics.

## `sources/bpf-next/drivers/irqchip/exynos-combiner.c`
- Purpose: chained irqchip for Samsung Exynos “combiner” blocks that aggregate 8 subinterrupts behind a parent IRQ.
- Important symbols: `struct combiner_chip_data`, `combiner_handle_cascade_irq()`, `combiner_irq_domain_map()`, `combiner_irq_domain_xlate()`, PM save/restore hooks.
- Dependencies/integration: creates a linear IRQ domain from DT, maps parent interrupts with `irq_of_parse_and_map()`, and uses chained handlers plus a simple mask/unmask chip.
- Behavior notes: each combiner group covers 8 sources, grouped into sets of 4 per MMIO block; domain hwirq is `combiner_nr * 8 + bit`.
- Risks/study notes: global `combiner_data`/`combiner_irq_domain` and `max_nr` imply singleton-style initialization; interrupt handling only services the first set bit per parent invocation.

## `sources/bpf-next/drivers/irqchip/irq-aclint-sswi.c`
- Purpose: RISC-V ACLINT software-interrupt controller driver providing Linux IPI delivery over per-hart SSWI registers.
- Important symbols: per-CPU `sswi_cpu_regs`, `aclint_sswi_ipi_send()`, `aclint_sswi_ipi_handle()`, `aclint_sswi_parse_irq()`, `aclint_sswi_probe()`, and T-HEAD-specific gating.
- Dependencies/integration: hooks into RISC-V INTC domains, `ipi_mux`, CPU hotplug states, OF IRQ/hart parsing, and vendor CSR checks for T-HEAD.
- Behavior notes: one shared `sswi_ipi_virq` is created once; multiple SSWI nodes may contribute per-CPU register mappings without re-registering the IRQ; incoming SSWI clears the pending bit then hands off to muxed IPIs.
- Risks/study notes: correctness depends on hart-index and hartid parsing matching CPU topology; controller only supports `RV_IRQ_SOFT` parents and rejects mismatches.

## `sources/bpf-next/drivers/irqchip/irq-al-fic.c`
- Purpose: driver for Amazon Annapurna Labs Fabric Interrupt Controller in wired-parent mode.
- Important symbols: `struct al_fic`, `al_fic_irq_set_type()`, `al_fic_irq_handler()`, `al_fic_register()`, `al_fic_wire_init()`.
- Dependencies/integration: uses generic-chip irqdomain helpers, DT mapping for parent IRQ and MMIO, and chained interrupt delivery.
- Behavior notes: one FIC instance manages 32 inputs; all inputs on a given FIC must share either level-high or rising-edge semantics, chosen on first configuration and enforced afterward.
- Risks/study notes: mixed trigger types on one controller are rejected by design; init masks all interrupts and clears pending cause before registration.

## `sources/bpf-next/drivers/irqchip/irq-alpine-msi.c`
- Purpose: MSI/MSI-X parent domain for Annapurna Labs Alpine platforms, translating MSI allocations into GIC SPIs via a middle IRQ domain.
- Important symbols: `struct alpine_msix_data`, bitmap allocators `alpine_msix_allocate_sgi()` / `free_sgi()`, `alpine_msix_compose_msi_msg()`, middle-domain alloc/free ops, `alpine_msix_init_domains()`.
- Dependencies/integration: depends on GIC irqdomain parenting, generic MSI library/domain helpers, DT properties `al,msi-base-spi` and `al,msi-num-spis`, and PCI MSI support.
- Behavior notes: MSI message address is synthesized from a base resource with cluster-target bits plus `(hwirq << 3)`; allocation reserves contiguous SPI ranges in a bitmap.
- Risks/study notes: naming uses “sgi” in helpers but the resource is actually GIC interrupt space described by `spi_first/num_spis`; parent GIC IRQ type is forced to rising edge after allocation.

## `sources/bpf-next/drivers/irqchip/irq-apple-aic.c`
- Purpose: large Apple AIC irqchip covering AIC v1/v2/v3 hardware IRQs, per-CPU FIQ sources, software-multiplexed IPIs, affinity, and KVM/vGIC maintenance integration.
- Important symbols: `struct aic_irq_chip`, `struct aic_info`, `aic_handle_irq()`, `aic_handle_fiq()`, `aic_irq_domain_translate()/alloc()`, `aic_init_smp()`, `aic_init_cpu()`, `aic_of_ic_init()`.
- Dependencies/integration: deeply tied to ARM64 exception handling, Apple implementation-defined sysregs, `ipi_mux`, cpuhp, DT binding `apple-aic.h`, and optional KVM VGIC wiring.
- Behavior notes: hardware IRQs and FIQs share one main domain distinguished by encoded hwirq type fields; AICv1 uses MMIO event/IPI registers, newer versions use separate die-strided blocks plus a second event mapping; fast IPI support is selected by compatible data and static keys.
- Risks/study notes: this file mixes top-level IRQ handling, FIQ decoding, timer/PMU special cases, CPU-affinity discovery, and EL1/EL2 remapping logic, so privilege mode assumptions are critical; some unsupported FIQ sources are merely detected and forcibly masked.

## `sources/bpf-next/drivers/irqchip/irq-armada-370-xp.c`
- Purpose: interrupt controller driver for Marvell Armada 370/XP-family MPIC, including global/per-CPU IRQs, optional IPIs, cascaded mode, suspend/resume, and PCI MSI domains.
- Important symbols: `struct mpic`, `mpic_irq_map()`, `mpic_handle_irq()`, `mpic_handle_cascade_irq()`, MSI helpers (`mpic_msi_*`), IPI helpers (`mpic_ipi_*`), `mpic_of_init()`.
- Dependencies/integration: uses ARM exception entry for top-level mode, chained parent IRQ for cascaded mode, MSI parent domains, SMP affinity/cpuhp, syscore suspend hooks, and DT resource/IRQ parsing.
- Behavior notes: global interrupts are masked/unmasked at controller-global level while per-CPU interrupts use per-CPU mask registers; IPI availability is inferred from absence of a parent IRQ; non-IPI platforms only expose the first 29 per-CPU interrupts in this implementation.
- Risks/study notes: controller semantics are subtle because enablement is split across global and per-CPU registers; MSI/IPI doorbells share resources and resume state; probe truncates supported IRQ count on cascaded platforms.

## `sources/bpf-next/drivers/irqchip/irq-aspeed-i2c-ic.c`
- Purpose: simple chained irqchip that demultiplexes one Aspeed I2C-controller interrupt into per-bus child IRQs.
- Important symbols: `struct aspeed_i2c_ic`, `aspeed_i2c_ic_irq_handler()`, `aspeed_i2c_ic_map_irq_domain()`.
- Dependencies/integration: DT-probed, one parent IRQ, one MMIO status register, linear domain of `ASPEED_I2C_IC_NUM_BUS` child interrupts, dummy irq chip.
- Behavior notes: handler reads a bitmask of bus interrupt status and dispatches each set bit as a simple child IRQ.
- Risks/study notes: masking/acking is delegated to upstream I2C block logic rather than this irqchip; this driver is purely a demux layer.

## `sources/bpf-next/drivers/irqchip/irq-aspeed-intc.c`
- Purpose: Aspeed AST2700 interrupt controller driver providing a 32-input chained irqchip with explicit enable/status registers.
- Important symbols: `struct aspeed_intc_ic`, handler `aspeed_intc_ic_irq_handler()`, chip ops `aspeed_intc_irq_mask()` / `unmask()`, linear-domain map helper.
- Dependencies/integration: uses two raw spinlocks, DT with potentially multiple parent IRQs, MMIO status clear semantics, and standard chained IRQ dispatch.
- Behavior notes: top-half holds `gic_lock` while iterating pending bits and writing back status clears; mask/unmask update a shared enable register under `intc_lock`.
- Risks/study notes: mask/unmask read the enable register before taking `intc_lock`, so read-modify-write atomicity deserves scrutiny; each parent IRQ gets the same chained handler attached.

## `sources/bpf-next/drivers/irqchip/irq-aspeed-scu-ic.c`
- Purpose: irqchip for Aspeed SCU-integrated interrupt controllers across AST24xx/25xx/26xx/27xx, supporting both combined enable/status and split IER/ISR layouts.
- Important symbols: `struct aspeed_scu_ic_variant`, `struct aspeed_scu_ic`, split vs combined handlers/mask ops, `aspeed_scu_ic_find_variant()`, `aspeed_scu_ic_of_init_common()`.
- Dependencies/integration: driven by per-compatible variant tables, DT MMIO/IRQ setup, chained parent IRQ, and a linear irqdomain sized by the variant.
- Behavior notes: older variants multiplex enable bits in low register half and status bits in high half; AST2700 variants use split registers and different IRQ counts/shifts.
- Risks/study notes: correctness depends heavily on variant metadata (`irq_shift`, `irq_enable`, `ier`, `isr`); affinity is explicitly unsupported.

## `sources/bpf-next/drivers/irqchip/irq-aspeed-vic.c`
- Purpose: top-level Aspeed VIC driver for 64 IRQs on newer Aspeed SoCs.
- Important symbols: `struct aspeed_vic`, `vic_init_hw()`, `avic_handle_irq()`, chip ops `avic_ack_irq()` / `mask` / `unmask`, domain map `avic_map()`.
- Dependencies/integration: root IRQ controller only, installs global `set_handle_irq`, uses DT simple domain creation, and relies on firmware-programmed sense for some sources.
- Behavior notes: source edge/level classification is read from hardware at init and cached in `edge_sources`; handler scans low then high 32-bit status banks and dispatches first pending IRQ repeatedly.
- Risks/study notes: singleton `system_avic` means no multi-instance support; trigger configuration is mostly assumed rather than programmed, except for initial clearing/masking.

## `sources/bpf-next/drivers/irqchip/irq-ath79-cpu.c`
- Purpose: Atheros/MIPS CPU interrupt dispatcher with optional DDR write-buffer flush association per interrupt line.
- Important symbols: `irq_wb_chan[]`, `plat_irq_dispatch()`, `ar79_cpu_intc_of_init()`, `ath79_cpu_irq_init()`.
- Dependencies/integration: hooks the MIPS low-level dispatch path, calls `ath79_ddr_wb_flush()` before servicing certain IRQs, and delegates base controller init to `mips_cpu_irq_of_init()` / `mips_cpu_irq_init()`.
- Behavior notes: DT properties `qca,ddr-wb-channels` and `qca,ddr-wb-channel-interrupts` populate the flush-channel lookup; dispatch services all pending cause bits from highest to lowest.
- Risks/study notes: `irq_wb_chan` is initialized with unsigned `-1` sentinels, so comparisons rely on wraparound semantics; this file is platform glue, not a standalone irqdomain driver.
