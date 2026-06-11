## `sources/bpf-next/arch/sparc/kernel/pci_common.c`
- Purpose: shared SPARC PCI host-bridge support for config-space access, OF property extraction, resource window registration, and generic PCI error scanning.
- Important symbols: `config_out_of_range()` gates bus access by `pci_first_busno/pci_last_busno`; `sun4u_config_mkaddr()` builds MMIO config-space addresses using `config_space_reg_bits`; `sun4u_*` and `sun4v_*` implement `struct pci_ops`; `pci_determine_mem_io_space()` parses OF `ranges`; `pci_get_pbm_props()` reads `bus-range` and `ino-bitmap`.
- Dependencies/config: relies on `struct pci_pbm_info` from `pci_impl.h`, OF properties (`ranges`, `bus-range`, `virtual-dma`, `ino-bitmap`), low-level config accessors `pci_config_read/write*`, and sun4v hypervisor helpers from `pci_sun4v.h`.
- Integration role: foundational utility layer used by controller-specific drivers (`fire`, `psycho`, `sabre`, `schizo`, `sun4v`) to populate PBM state and attach correct `pci_ops`.
- Risks: sun4u host-bridge config accesses have chipset-specific size quirks and recursive split reads/writes; misaligned accesses only log and return success; missing OF `ranges` or missing IO/MEM windows hard-stop via `prom_halt()`.
- Study notes: the `type` field decoded from `ranges` drives config/io/mem/mem64 window setup; `mem64_space` is trimmed to avoid overlap with `mem_space`; error scanners recurse buses and clear device status bits after logging.

## `sources/bpf-next/arch/sparc/kernel/pci_fire.c`
- Purpose: SUN4U FIRE PCIe host-controller driver with IOMMU, MSI queue management, hardware init, and platform-driver probe.
- Important symbols: `pci_fire_pbm_iommu_init()` programs FIRE IOMMU registers and enables translation; `pci_fire_msiq_ops` supplies MSI queue operations; `pci_fire_hw_init()` writes parity/reset/TLU/LPU/DMC/PEC registers; `pci_fire_pbm_init()` wires PBM state and scans the bus; `fire_probe()` allocates `pci_pbm_info` and `iommu`.
- Dependencies/config: built around `pci_impl.h`, `iommu_table_init()`, `sparc64_pbm_msi_init()`, `build_irq()`, OF `reg`/`portid`, and `CONFIG_PCI_MSI`.
- Integration role: controller-specific entry point for `compatible = "pciex108e,80f0"`, selecting `sun4u_pci_ops`, setting `config_space_reg_bits = 12`, and linking discovered PBMs into `pci_pbm_root`.
- Risks: many magic register constants with little abstraction; MSI queue storage is fixed at 512 KiB; IRQ controller selection in `pci_fire_msiq_build_irq()` is marked `XXX`; cleanup is probe-time only, with no remove path shown.
- Study notes: FIRE has no `virtual-dma` OF property here, so the driver hardcodes a 1 GiB DVMA aperture; MSI programming explicitly maps MSI numbers to event queues before enabling `MSI_MAP_VALID`.

## `sources/bpf-next/arch/sparc/kernel/pci_impl.h`
- Purpose: central internal header for SPARC PCI host-bridge drivers, defining PBM state and shared interfaces.
- Important symbols: `struct pci_pbm_info` aggregates controller/PBM register bases, OF metadata, resource windows, config-space characteristics, IOMMU/STC state, PCI bus numbers, and optional MSI state; `struct sparc64_msiq_ops` defines the controller-specific MSI queue contract.
- Dependencies/config: includes core Linux PCI/MSI types plus SPARC `prom`, `io`, and `iommu` headers; MSI members are gated by `CONFIG_PCI_MSI`.
- Integration role: this is the shared ABI between `pci_common.c`, controller drivers, and `pci_msi.c`; exported globals `pci_pbm_root` and `pci_num_pbms` let probes form the discovered PBM list.
- Risks: one structure carries many chipset-specific responsibilities, so fields are valid only for some controllers; callers must know whether config-space width is 8 vs 12 bits and whether IOMMU/STC/MSI facilities exist.
- Study notes: `config_space_reg_bits` is the key knob separating PCI vs PCIe config encoding; MSI setup/teardown callbacks are stored per PBM rather than globally.

## `sources/bpf-next/arch/sparc/kernel/pci_msi.c`
- Purpose: common sparc64 MSI layer that sits above controller-specific MSI queue operations and below generic PCI MSI plumbing.
- Important symbols: `sparc64_msiq_interrupt()` drains one MSI queue and dispatches `generic_handle_irq()` using `pbm->msi_irq_table`; `pick_msiq()` round-robins queues; `sparc64_setup_msi_irq()` allocates Linux IRQs, controller MSI numbers, and writes MSI messages; `sparc64_pbm_msi_init()` parses OF MSI properties and brings queues online.
- Dependencies/config: depends on `pci_impl.h`, OF properties like `#msi-eqs`, `msi-eq-size`, `msi-ranges`, `msi-address-ranges`, and controller `sparc64_msiq_ops`.
- Integration role: reused by FIRE and sun4v; after successful init it installs `pbm->setup_msi_irq` and `pbm->teardown_msi_irq` hooks for PCI core use.
- Risks: teardown linearly scans `msi_irq_table`; partial initialization falls back to “No MSI support” after freeing intermediates; queue IRQ request failure aborts all MSI enablement.
- Study notes: the queue cookie array binds queue IDs to interrupt handlers, while the bitmap tracks allocatable MSI numbers separately from Linux IRQ numbers.

## `sources/bpf-next/arch/sparc/kernel/pci_psycho.c`
- Purpose: PSYCHO/U2P PCI controller driver with controller/PBM init, shared-IOMMU handling across sibling PBMs, streaming-buffer setup, and extensive error interrupt reporting.
- Important symbols: `psycho_ue_intr()` and `psycho_ce_intr()` decode controller ECC error registers; `psycho_register_error_handlers()` requests UE/CE/PCIERR IRQs and enables ECC/PCI error bits; `psycho_pbm_strbuf_init()` configures PBM-local streaming buffers; `psycho_probe()` discovers siblings by `upa-portid`, shares IOMMU if needed, and initializes PBM A/B-specific registers.
- Dependencies/config: uses helpers from `iommu_common.h` and `psycho_common.h`, `psycho_iommu_init()`, `psycho_pcierr_intr`, OF `reg` and `upa-portid`, and optional Starfire hookup.
- Integration role: binds `compatible = "pci108e,8000"`, populates per-PBM register addresses, and adds each PBM to the global root list while cross-linking siblings.
- Risks: several interrupts are intentionally shared and some `request_irq()` results are ignored; error handling assumes controller-specific IRQ property ordering; sibling linkage and shared-IOMMU ownership require careful cleanup paths.
- Study notes: PBM A/B selection is inferred from bits in `reg[0].phys_addr`; controller-level init enables arbitration and applies an erratum workaround by disabling DMA-write/PIO-read sync.

## `sources/bpf-next/arch/sparc/kernel/pci_sabre.c`
- Purpose: Sabre/Hummingbird PCI host-bridge driver with IOMMU setup, APB bridge fixups, error interrupt handling, and bus scan.
- Important symbols: `sabre_ue_intr()` and `sabre_ce_intr()` log DMA/ECC faults; `sabre_register_error_handlers()` clears AFSRs then requests UE/CE/PCIERR IRQs; `apb_init()` reprograms Sun Simba/APB bridge command/status/latency fields; `sabre_probe()` maps controller/config space, clears interrupt registers, parses `virtual-dma`, and initializes the IOMMU.
- Dependencies/config: uses `psycho_iommu_init()`/`psycho_check_iommu_error()` from the shared psycho path, OF `reg`, `virtual-dma`, `upa-portid`, and match data to distinguish Hummingbird.
- Integration role: handles `compatible = "pci108e,a001"` and `"pci108e,a000"`, sets Sabre-specific AFSR/AFAR/CSR offsets, scans a single root bus, and stores the PBM globally.
- Risks: explicitly rejects multiple Sabre controllers via a static `once`; `virtual-dma` size handling is hardcoded to a few apertures; APB assumptions only apply when the downstream bridge matches Simba IDs.
- Study notes: non-Hummingbird systems infer Hummingbird mode by scanning CPU nodes for `SUNW,UltraSPARC-IIe`; the root bus is assumed to be bus 0 and only one controller is considered supported.

## `sources/bpf-next/arch/sparc/kernel/pci_schizo.c`
- Purpose: SCHIZO/SCHIZO+/TOMATILLO PCI controller driver covering config access, IOMMU/STC init, bus scan, and rich controller/PBM/Safari/JBUS error handling.
- Important symbols: `schizo_pci_config_mkaddr()` encodes sun4u-style config addresses relative to `pci_first_busno`; `schizo_check_iommu_error_pbm()` and `__schizo_check_stc_error_pbm()` dump and clear diagnostic state; `schizo_ue_intr()`, `schizo_ce_intr()`, `schizo_pcierr_intr()`, `schizo_safarierr_intr()` decode controller and bus errors; `schizo_pbm_iommu_init()` programs per-PBM IOMMU; `schizo_pbm_hw_init()` applies chipset-specific PCI control/diagnostic settings.
- Dependencies/config: OF `reg`, `virtual-dma`, `version#`, `module-version#`, `portid`, `66mhz-capable`, `no-bus-parking`; helpers from `iommu_common.h`; low-level UPA MMIO access.
- Integration role: matches three compatibles and chooses chip type from match data; initializes PBMs, links siblings by `portid` or `portid ^ 1` for Tomatillo, then scans the bus and registers chipset-appropriate error handlers.
- Risks: diagnostic probing intentionally invalidates STC/IOMMU entries and is labeled dangerous; many hardware workarounds are chip-version dependent; Safari/JBUS error policy differs between Schizo and Tomatillo and is register-heavy.
- Study notes: Tomatillo lacks a streaming cache, so `schizo_pbm_strbuf_init()` early-outs; IOMMU defaults to a fallback DVMA aperture if `virtual-dma` is absent.

## `sources/bpf-next/arch/sparc/kernel/pci_sun4v.c`
- Purpose: sun4v virtual PCI host-bridge driver, DMA/IOMMU implementation, optional ATU/IOTSB support, MSI queue setup, and HV API negotiation.
- Important symbols: `iommu_batch_*()` batch page-list hypercalls per CPU; `dma_4v_*()` implements `dma_map_ops`; `pci_sun4v_iommu_init()` builds the legacy hypervisor-managed software map from `virtual-dma`; `pci_sun4v_atu_init()` allocates a 64-bit IOTSB-backed ATU aperture; `pci_sun4v_msiq_ops` provides sun4v MSI queue behavior; `pci_sun4v_probe()` negotiates HV API groups and installs `dma_ops`.
- Dependencies/config: heavy use of `pci_sun4v.h` hypervisor call wrappers, `sun4v_hvapi_register()`, OF `reg`, `virtual-dma`, `iommu-address-ranges`, `iommu-pagesizes`, NUMA node lookup, and generic IOMMU helpers.
- Integration role: matches `compatible = "SUNW,sun4v-pci"`, creates PBM/IOMMU/optional ATU state, sets `sun4v_pci_ops`, and becomes the DMA backend for the platform.
- Risks: ATU init failure is tolerated and silently downgrades to legacy 32-bit IOMMU; DMA mapping code assumes interrupt-disabled batching and relies on hypervisor return semantics; `DMA_ATTR_MMIO` path is intentionally rejected with a warning.
- Study notes: `vpci_versions` is negotiated from newest to oldest supported PCI HV interface; ATU is used only when device DMA mask exceeds 32 bits and `iommu->atu` exists.

## `sources/bpf-next/arch/sparc/kernel/pci_sun4v.h`
- Purpose: declarations for sun4v PCI hypervisor call wrappers.
- Important symbols: prototypes cover legacy IOMMU map/demap/getmap, config get/put, MSI queue/MSI/message control, and v2 ATU/IOTSB operations (`pci_sun4v_iotsb_*`).
- Dependencies/config: uses `u64`; the semantics implied by names match hypervisor-facing IDs and state enums used in `pci_sun4v.c`.
- Integration role: C-side interface consumed by `pci_common.c` and `pci_sun4v.c`, with implementations in `pci_sun4v_asm.S`.
- Risks: header exposes raw hypervisor calling surface with minimal type safety; callers must supply already-encoded device IDs, queue IDs, and physical addresses.
- Study notes: the split between `iommu_*` and `iotsb_*` APIs mirrors legacy 32-bit DVMA vs ATU-backed 64-bit mapping support.

## `sources/bpf-next/arch/sparc/kernel/pci_sun4v_asm.S`
- Purpose: SPARC assembly wrappers around sun4v PCI fast-trap hypervisor calls.
- Important symbols: one `ENTRY/ENDPROC` per HV function, including `pci_sun4v_iommu_map`, `pci_sun4v_config_get/put`, MSIQ/MSI/message operations, and IOTSB config/bind/map/demap.
- Dependencies/config: uses `HV_FAST_*` trap IDs from `asm/hypervisor.h`; arguments and return-value shuffling follow SPARC calling convention and sometimes store output registers into caller-provided pointers.
- Integration role: low-level ABI boundary between C code and hypervisor services; all higher-level sun4v PCI DMA/config/MSI logic depends on these wrappers.
- Risks: several wrappers normalize errors differently (`iommu_map` returns negative status or mapped count, `config_get` returns all ones on error, others return raw status); misuse of argument order would be hard to debug.
- Study notes: many wrappers preserve `%o5` or use `%g1` as a temporary because `%o5` carries the fast-trap selector.

## `sources/bpf-next/arch/sparc/kernel/pcic.c`
- Purpose: MicroSPARC-IIep PCIC host-controller driver for sun4m-class systems, including config-space access, interrupt routing, timer hookup, and NMI-based speculative access recovery.
- Important symbols: board-specific interrupt maps (`pcic_i_*`, `pcic_known_sysnames`); `pcic_read/write_config*()` perform indirect config cycles through PCIC registers; `pcic_probe()` maps PROM-described resources and selects an IRQ map by system name; `pcibios_fixup_bus()` attaches PROM cookies, rewrites I/O BARs into MMIO aliases, and assigns IRQs; `pci_time_init()` hooks the PCIC timer into SPARC clock facilities.
- Dependencies/config: uses PROM interfaces directly, `struct linux_pcic`/`linux_pbm_info`/`pcidev_cookie` from SPARC headers, custom NMI trap patching, and architecture IRQ/timer infrastructure.
- Integration role: legacy single-controller path outside the sparc64 PBM framework; provides `pcic_ops`, `pcic_build_device_irq()`, and timer/IRQ glue for IIep systems.
- Risks: interrupt routing is explicitly hardcoded because PROM data is insufficient; only bus 0 is supported; I/O BAR rewriting depends on a fixed alias window and warns that high I/O-space devices may oops.
- Study notes: speculative config reads can trap via NMI, with `pcic_nmi()` advancing `pc/npc` to skip the faulting load; `pcic_init()` disables IOTLB translation and widens DMA memory space before scanning devices.

## `sources/bpf-next/arch/sparc/kernel/pcr.c`
- Purpose: generic sparc64 performance-counter backend used by perf, oprofile, and the NMI watchdog.
- Important symbols: `deferred_pcr_work_irq()` and `arch_irq_work_raise()` defer work from PIL 15 counter interrupts; `direct_pcr_ops`, `n2_pcr_ops`, `n4_pcr_ops`, `n5_pcr_ops`, `m7_pcr_ops` define chip-specific register access and NMI settings; `register_perf_hsvc()` negotiates sun4v perf HV services; `pcr_arch_init()` selects `pcr_ops` and starts NMI infrastructure.
- Dependencies/config: depends on SPARC register access, sun4v perf hypercalls, `tlb_type`, `sun4v_chip_type`, and `nmi_init()`.
- Integration role: exports the active `pcr_ops` used by `perf_event.c` and other performance-counter users.
- Risks: unsupported CPU types return `-ENODEV`; hypervisor registration is required on sun4v and failure disables PMU support; some chips use direct register writes while others must go through HV services.
- Study notes: Niagara2+ alters the NMI reload period and may route `%pcr` writes through hypervisor perf registers when specific trace bits are set.

## `sources/bpf-next/arch/sparc/kernel/perf_event.c`
- Purpose: sparc64 PMU driver for Linux perf, including event encoding, scheduling constraints, overflow handling, callchain capture, and coordination with the NMI watchdog.
- Important symbols: `struct cpu_hw_events` tracks per-CPU active events and software PCR images; `struct sparc_pmu` describes per-chip PMU behavior; large `*_event_map` and `*_cache_map` tables encode supported events; `sparc_check_constraints()` handles dual-counter conflict logic on older chips; `sparc_pmu_*` implement PMU add/del/start/stop/read/txn hooks; `perf_event_nmi_handler()` processes counter overflows from NMI context.
- Dependencies/config: depends on `pcr_ops` from `pcr.c`, die notifier/NMI infrastructure, perf core APIs, stack walking helpers, and chip-type string `sparc_pmu_type`.
- Integration role: registers the `"cpu"` PMU at `pure_initcall`, then serves as the architecture perf backend with per-chip behavior selected at boot.
- Risks: older PMUs share a single PCR for two counters, forcing awkward “nop event” programming and common exclude-mask requirements; scheduling conflicts are manually resolved; hypervisor tracing is intentionally unsupported on Niagara4/M7 precise overflow paths.
- Study notes: PMU support is split between pre-T4 dual-counter shared-PCR designs and T4+/M7 multi-PCR designs; `perf_event_grab_pmc()` stops the NMI watchdog before perf starts using counters.

## `sources/bpf-next/arch/sparc/kernel/pmc.c`
- Purpose: simple power-management controller driver for SPARCstation Voyager that installs a CPU idle callback.
- Important symbols: `pmc_swift_idle()` sets `PMC_IDLE_ON` in `PMC_IDLE_REG`; `pmc_probe()` maps the device register block and assigns `sparc_idle` unless `PMC_NO_IDLE` is defined.
- Dependencies/config: OF match on `"SUNW,pmc"`, SBus byte accessors, optional debug LED/idle disable compile-time flags.
- Integration role: lightweight platform driver that affects system idle behavior once probed.
- Risks: global `regs` and global `sparc_idle` replacement make this effectively singleton; no remove/unmap path is shown.
- Study notes: the file is intentionally minimal and uses compile-time debug hooks rather than runtime controls.

## `sources/bpf-next/arch/sparc/kernel/power.c`
- Purpose: platform power-button/control driver that maps a power register and triggers orderly shutdown on button IRQs.
- Important symbols: `power_handler()` calls `orderly_poweroff(true)`; `has_button_interrupt()` requires both a non-`0xffffffff` IRQ and OF `button` property; `power_probe()` maps the first resource and requests the IRQ if present.
- Dependencies/config: OF match on node name `"power"`, platform `archdata.irqs[0]`, `of_ioremap()`, and reboot core.
- Integration role: built-in platform driver for power-button capable systems; mainly event-driven, with the mapped register currently only logged.
- Risks: `power_reg` is set but otherwise unused in this file; IRQ registration failure is logged but not fatal; status decoding is left as a `FIXME`.
- Study notes: this is a very small integration layer, so behavioral complexity likely lives in firmware/device semantics not shown here.
