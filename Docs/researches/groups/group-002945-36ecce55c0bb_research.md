## `sources/bpf-next/drivers/parport/share.c`
- Purpose: parallel-port core resource manager. It owns port/driver/device registration on a custom `parport` bus, reference counting, port discovery, and cooperative claiming/releasing of shared parallel ports.
- Important symbols: `parport_bus_type`, `parport_register_port()`, `parport_announce_port()`, `parport_remove_port()`, `__parport_register_driver()`, `parport_register_dev_model()`, `parport_claim()`, `parport_claim_or_block()`, `parport_release()`, and the fallback `dead_ops` used after a port is removed.
- Dependencies/integration: tied to Linux device model (`device_register()`, `driver_register()`, bus iteration), proc helpers (`parport_proc_*`), optional IEEE1284 daisy-chain support, module autoload via `request_module("parport_lowlevel")`, and low-level port ops supplied by hardware drivers.
- Risks/study notes: concurrency is central (`registration_lock`, multiple spinlocks, `cad_lock`); comments explicitly admit missing locking in `parport_release()` wait-list scans, so wakeup/claim paths deserve scrutiny. Lifetime rules are subtle: ports and devices rely on `device` refcounts plus module refs on `port->ops->owner`.

## `sources/bpf-next/drivers/pci/Kconfig`
- Purpose: top-level PCI core configuration menu. It gates generic PCI support, core subsystems, optional features, and pulls in PCIe/hotplug/controller/endpoint submenus.
- Important configuration: `PCI`, `PCI_MSI`, `PCI_QUIRKS`, `PCI_IOV`, `PCI_PRI`, `PCI_PASID`, `PCI_P2PDMA`, `PCI_DOE`, `PCI_TSM`, `PCI_DYNAMIC_OF_NODES`, `VGA_ARB`, and the expert choice controlling compile-time PCIe bus tuning (`PCIE_BUS_*`).
- Dependencies/integration: many options select core helpers (`GENERIC_MSI_IRQ`, `IRQ_MSI_LIB`, `OF_DYNAMIC`, `NLS`) or depend on architecture/runtime facilities (`MMU`, `ZONE_DEVICE`, `LEDS_CLASS`, `OF_IRQ`, `XEN_PV`, `HYPERV_VMBUS`).
- Risks/study notes: config relationships are policy-bearing. `PCI_ATS` is auto-selected by several features, `PCI_MSI` is broadly assumed by controller drivers, and the bus-tuning choice can be overridden at boot with `pci=` parameters.

## `sources/bpf-next/drivers/pci/Makefile`
- Purpose: build map for the PCI core and optional subcomponents.
- Important contents: `CONFIG_PCI` builds the main core objects (`access.o`, `bus.o`, `probe.o`, `pci.o`, `setup-bus.o`, etc.) and recurses into `msi/`, `pcie/`, and `pwrctrl/`.
- Dependencies/integration: optional objects track Kconfig directly, e.g. `quirks.o` on `CONFIG_PCI_QUIRKS`, `ats.o` on `CONFIG_PCI_ATS`, `iov.o` on `CONFIG_PCI_IOV`, `doe.o`/`ide.o`/`tsm.o`, controller subdirs, and tracing via `trace.o`.
- Risks/study notes: this file shows feature-to-object ownership. `subdir-ccflags-$(CONFIG_PCI_DEBUG) := -DDEBUG` means debug logging is compile-time enabled across the PCI directory, not per-file.

## `sources/bpf-next/drivers/pci/access.c`
- Purpose: central PCI config-space access layer. It wraps raw bus ops with alignment checks, serialization, generic MMIO access helpers, user-facing config blocking, and PCIe capability accessors.
- Important symbols: global `pci_lock`; `pci_bus_read/write_config_{byte,word,dword}`; `pci_generic_config_{read,write}` and `*_read32/*_write32`; `pci_cfg_access_lock/trylock/unlock`; `pcie_capability_*`; and device-level `pci_read/write_config_*`.
- Dependencies/integration: relies on `struct pci_bus::ops`, `map_bus()`, `pcibios_err_to_errno()`, PCIe type helpers, and per-device `pcie_cap_lock`. `CONFIG_PCI_LOCKLESS_CONFIG` disables the global config lock macros.
- Risks/study notes: `pci_generic_config_write32()` warns about possible adjacent RW1C corruption when emulating sub-dword writes with RMW; that is an ABI/hardware correctness hazard. The user-access blocking path uses a single global waitqueue and per-device `block_cfg_access`, so suspend/reset paths likely depend on it.

## `sources/bpf-next/drivers/pci/ats.c`
- Purpose: PCIe ATS/PRI/PASID capability management for the PCI core.
- Important symbols: `pci_ats_init()`, `pci_prepare_ats()`, `pci_enable_ats()`, `pci_disable_ats()`, `pci_ats_queue_depth()`, plus PRI helpers under `CONFIG_PCI_PRI` and PASID helpers under `CONFIG_PCI_PASID`.
- Dependencies/integration: capability offsets are cached in `struct pci_dev` (`ats_cap`, `pri_cap`, `pasid_cap`), then standard config-space accessors program the control/status registers. VF behavior is explicitly tied to PF state via `pci_physfn()`.
- Risks/study notes: many paths enforce spec constraints rather than just capability presence, e.g. ATS blocked for untrusted devices, PASID requiring ACS RR/UF, PRI expecting `STOPPED`, PF-before-VF sequencing, and page-shift validation. Restoration helpers imply these states must survive reset/resume flows elsewhere.

## `sources/bpf-next/drivers/pci/bus.c`
- Purpose: PCI bus-level resource bookkeeping, bridge-window allocation, device publication, and recursive bus walking.
- Important symbols: resource list helpers (`pci_add_resource*`, `pci_bus_add/remove_resource*`, `devm_request_pci_bus_resources()`), allocation (`pci_bus_alloc_resource()`), clipping (`pci_bus_clip_resource()`), device start (`pci_bus_add_device(s)`), and walkers (`pci_walk_bus*`).
- Dependencies/integration: interacts with host-bridge windows, generic resource APIs, OF node creation, sysfs/proc attachment, runtime PM, final fixups, and `pci_bus_sem` for topology walks.
- Risks/study notes: address allocation is bus-address aware via `pcibios_resource_to_bus()`/`pcibios_bus_to_resource()`, which matters for non-identity host bridges. `pci_bus_add_device()` sequences fixups, state save, PM enable, and driver probing, so ordering is deliberate.

## `sources/bpf-next/drivers/pci/controller/Kconfig`
- Purpose: menu of PCI host/controller drivers outside the generic PCI core.
- Important configuration: per-SoC host/endpoint drivers such as `PCI_AARDVARK`, `PCIE_APPLE`, `PCIE_BRCMSTB`, `PCI_HOST_GENERIC`, `VMD`, `PCI_MVEBU`, `PCIE_MEDIATEK*`, `PCIE_XILINX*`, `PCI_LOONGSON`, `PCIE_ASPEED`, and submenus for Cadence/DWC/Mobiveil/PLDA.
- Dependencies/integration: options encode platform constraints (`ARCH_*`, `OF`, `ACPI`, `PCI_MSI`, `PCI_ENDPOINT`) and often select shared support like `PCI_HOST_COMMON`, `PCI_BRIDGE_EMUL`, `IRQ_MSI_LIB`, or `PCI_PWRCTRL_GENERIC`.
- Risks/study notes: this file is the controller taxonomy. Shared IP families are split between generic support and glue drivers; several controllers support both host and endpoint mode through paired symbols.

## `sources/bpf-next/drivers/pci/controller/Makefile`
- Purpose: build map for controller drivers and shared controller subdirectories.
- Important contents: direct object bindings for many SoC drivers, unconditional inclusion of `dwc/`, `mobiveil/`, and `plda/`, plus ACPI quirk-driven always-built ARM64 objects under `CONFIG_ACPI && CONFIG_PCI_QUIRKS`.
- Dependencies/integration: Kconfig symbols feed object selection one-for-one; `PCI_HOST_COMMON` builds `pci-host-common.o`, while IP-family directories contribute further glue/core layers.
- Risks/study notes: the ARM64 ACPI quirk block is notable because it builds vendor files even when the DT driver option is off, so those sources contain shared ECAM quirk logic beyond pure DT probing.

## `sources/bpf-next/drivers/pci/controller/cadence/Kconfig`
- Purpose: Cadence PCIe IP family menu, separating common core, host/EP roles, generic platform glue, and SoC-specific wrappers.
- Important configuration: `PCIE_CADENCE`, role helpers `PCIE_CADENCE_HOST`/`EP`, generic `PCIE_CADENCE_PLAT_*`, and SoC glue options `PCI_SKY1_HOST`, `PCIE_SG2042_HOST`, `PCI_J721E_HOST`, `PCI_J721E_EP`.
- Dependencies/integration: host/EP options select the shared Cadence role libraries; SoC drivers layer extra dependencies like `PCI_ECAM`, `OF`, `PCI_ENDPOINT`, or architecture gates.
- Risks/study notes: `PCI_J721E` is a shared umbrella selected by host/EP leaf symbols, which explains why the source can compile both paths with `IS_ENABLED()` checks.

## `sources/bpf-next/drivers/pci/controller/cadence/Makefile`
- Purpose: build composition for Cadence PCIe core, role libraries, and SoC glue.
- Important contents: composite modules `pcie-cadence-mod`, `pcie-cadence-host-mod`, `pcie-cadence-ep-mod`; plus glue objects `pcie-cadence-plat.o`, `pci-j721e.o`, `pcie-sg2042.o`, `pci-sky1.o`.
- Dependencies/integration: HPA-specific support is baked into the common/host module object lists (`pcie-cadence-hpa.o`, `pcie-cadence-host-hpa.o`), so both LGA and HPA register models live under one family.
- Risks/study notes: the module splits show layering clearly: generic Cadence register helpers, host common policy, then SoC wrappers.

## `sources/bpf-next/drivers/pci/controller/cadence/pci-j721e.c`
- Purpose: TI J721E/J7200/AM64/J784S4/J722S Cadence-based wrapper supporting both root-complex and endpoint modes.
- Important symbols: `struct j721e_pcie`, `struct j721e_pcie_data`, `j721e_pcie_ctrl_init()`, custom root-bus config ops (`cdns_ti_pcie_config_read/write`), runtime link ops, linkdown IRQ handling, and the `of_device_id` table that encodes SoC quirks.
- Dependencies/integration: wraps Cadence core structs `cdns_pcie_rc`/`cdns_pcie_ep`, programs TI syscon strap registers through `regmap`, manages PHY/clock/reset GPIO/runtime PM, and dispatches into `cdns_pcie_host_setup()` or `cdns_pcie_ep_setup()`.
- Risks/study notes: root-bus config space sometimes forces 32-bit RMW access because some variants disallow byte access. Power sequencing is critical: `j721e_pcie_ctrl_init()` intentionally powers the controller off before changing strap-derived mode/speed/lane settings, then powers it back on.

## `sources/bpf-next/drivers/pci/controller/cadence/pci-sky1.c`
- Purpose: CIX SKY1 host-mode Cadence HPA wrapper.
- Important symbols: `struct sky1_pcie`, `sky1_pcie_resource_get()`, link ops using strap/status registers, ECAM setup via `pci_ecam_create()`, and `cdns_pcie_hpa_host_setup()`.
- Dependencies/integration: combines generic ECAM config ops with Cadence HPA host library, supplies SoC-specific register bank offsets through `struct cdns_plat_pcie_of_data`, and marks `rc->ecam_supported = 1` plus `rc->no_inbound_map = 1`.
- Risks/study notes: resource naming is part of the contract (`reg`, `cfg`, `rcsu_strap`, `rcsu_status`, `msg`). Because inbound mapping is disabled, DMA/address-translation behavior is intentionally more constrained than generic Cadence host setups.

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-ep.c`
- Purpose: Cadence endpoint-controller implementation backing the Linux `pci_epc` API.
- Important symbols: BAR programming (`cdns_pcie_ep_set_bar/clear_bar`), outbound window management (`map_addr/unmap_addr`), MSI/MSI-X/INTx setup and raise paths, SR-IOV VF function translation, endpoint start (`cdns_pcie_ep_start()`), and exported setup/disable entry points.
- Dependencies/integration: sits on `struct cdns_pcie_ep`, talks to Cadence LM/AT registers, allocates IRQ-trigger memory through `pci_epc_mem_*`, exposes `pci_epc_ops`, and optionally applies quirks like detect-quiet delay or FLR disable.
- Risks/study notes: region 0 is reserved for interrupt writes, so outbound window pressure matters. MSI/MSI-X delivery depends on host-programmed capability state and writes into mapped CPU memory that emits TLPs; incorrect region reuse would break interrupts. VF handling is limited in places, e.g. only VF#1 gets `deviceid` programming in `write_header()`.

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-host-common.c`
- Purpose: shared host-side policy/utilities used by both LGA and HPA Cadence host drivers.
- Important symbols: `bar_max_size[]`, `cdns_pcie_host_wait_for_link()`, `cdns_pcie_retrain()`, `cdns_pcie_host_start_link()`, BAR selection helpers, dma-range sorting, and host inbound BAR mapping orchestration.
- Dependencies/integration: parameterized via callback types from the header, especially `cdns_pcie_host_bar_ib_cfg`, so hardware-specific files provide actual BAR programming while this file handles sizing/splitting policy.
- Risks/study notes: BAR mapping may split a single DMA window across multiple inbound BARs if it does not fit the smallest available BAR. The code sorts `dma_ranges` largest-first, so mapping order is intentional and affects BAR utilization.

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-host-common.h`
- Purpose: declarations for Cadence host shared logic and callback types.
- Important symbols: `bar_max_size[]`, `cdns_pcie_host_bar_ib_cfg`, `cdns_pcie_linkup_func`, and prototypes for link-wait/retrain/BAR-selection/dma-range mapping helpers.
- Dependencies/integration: consumed by both `pcie-cadence-host.c` and `pcie-cadence-host-hpa.c`, keeping hardware-independent host policy separate from register programming.
- Risks/study notes: `cdns_pcie_host_bar_ib_config()` is only declared here; the actual implementation lives in the LGA host file, while HPA provides its own similarly shaped static helper.

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-host-hpa.c`
- Purpose: host-mode support for the Cadence HPA register model.
- Important symbols: `cdns_pci_hpa_map_bus()`, HPA-specific host ops, PTM enable, HPA inbound BAR programming, root-port init, outbound config-region creation, address-translation setup, and exported `cdns_pcie_hpa_host_setup()/link_setup()`.
- Dependencies/integration: uses HPA register-bank helpers/macros, shared host-common mapping policy, optional ECAM support, and normal-message windows via `msg_res`.
- Risks/study notes: config access path dynamically reprograms outbound region 0 per access, including bus/devfn fields. HPA inbound BAR encoding differs from LGA, especially `RP_NO_BAR` handling and aperture macros, so mixing the two models would be incorrect.

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-host.c`
- Purpose: host-mode support for the original Cadence LGA register model.
- Important symbols: `cdns_pci_map_bus()`, PTM enable/disable, root-port init/deinit, inbound BAR config `cdns_pcie_host_bar_ib_config()`, outbound/inbound translation setup and teardown, `cdns_pcie_host_disable()`, and `cdns_pcie_host_setup()`.
- Dependencies/integration: uses shared host-common logic, generic Cadence helpers, DT properties `vendor-id`/`device-id`, and bridges into `pci_host_probe()`.
- Risks/study notes: `cdns_pcie_host_link_setup()` returns `0` even if `cdns_pcie_host_start_link()` times out, only logging via `dev_dbg`; that is a notable behavior choice because probe can continue after link failure. Teardown explicitly removes the Linux root bus before deprogramming translation/link state.

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-hpa-regs.h`
- Purpose: macro/register definition header for the Cadence HPA register layout.
- Important contents: bank base offsets, HPA LM/AT register definitions, BAR config encodings, outbound/inbound translation fields, PTM control, PHY status/config bits, and normal-message routing constants.
- Dependencies/integration: consumed by HPA-specific code and by the common Cadence header so one `struct cdns_pcie` can serve either register model through `cdns_pcie_reg_offsets`.
- Risks/study notes: HPA field layouts differ materially from LGA, including descriptor bit positions and register-bank addressing. This header is ABI-relevant for any SoC glue populating `cdns_plat_pcie_of_data`.

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-hpa.c`
- Purpose: HPA generic helpers shared across host/other HPA-aware Cadence code.
- Important symbols: `cdns_pcie_hpa_link_up()`, `cdns_pcie_hpa_detect_quiet_min_delay_set()`, `cdns_pcie_hpa_set_outbound_region()`, and `_for_normal_msg()`.
- Dependencies/integration: relies on register-bank-aware accessors and `pcie->is_rc` to decide whether bus/devfn must be explicitly supplied in descriptors.
- Risks/study notes: outbound region sizing rounds up to a power of two and enforces a minimum 256-byte aperture (`nbits >= 8`), which is a hardware programming detail that upper layers implicitly depend on.

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-lga-regs.h`
- Purpose: macro/register definition header for the original Cadence LGA register layout.
- Important contents: LM/RP/AT register bases, BAR config encodings, endpoint function config-space offsets, outbound/inbound translation fields, LTSSM delay bits, and normal-message encoding.
- Dependencies/integration: this is the register ABI for `pcie-cadence.c`, `pcie-cadence-host.c`, and `pcie-cadence-ep.c`.
- Risks/study notes: several macros encode hardware semantics directly, e.g. mandatory hardcoded RID bit in RC mode and aperture encodings adjusted by `-2` or similar shifts. Comparing with the HPA header is useful because the two generations are not interchangeable.

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-plat.c`
- Purpose: generic Cadence platform-bus glue for either host or endpoint mode.
- Important symbols: `struct cdns_plat_pcie`, `cdns_plat_cpu_addr_fixup()`, `cdns_plat_pcie_probe()`, `cdns_plat_pcie_shutdown()`, and DT match data distinguishing `"cdns,cdns-pcie-host"` vs `"cdns,cdns-pcie-ep"`.
- Dependencies/integration: delegates nearly everything to generic Cadence host/EP setup after allocating the right wrapper object, initializing PHYs, and enabling runtime PM.
- Risks/study notes: the error path returns `0` after cleanup rather than propagating `ret`, which is unusual and worth verifying against expected probe semantics. CPU-to-bus address fixup masks to `0x0FFFFFFF`, so platform address translation is non-identity by design.

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence.c`
- Purpose: core Cadence family helpers independent of specific host/EP wrappers.
- Important symbols: capability scanners (`cdns_pcie_find_capability/ext_capability`), generic link status and detect-quiet tuning, LGA outbound-region helpers, region reset, PHY lifecycle (`init/enable/disable`), and shared suspend/resume PM ops.
- Dependencies/integration: uses `PCI_FIND_NEXT_CAP` helpers from PCI core, generic PHY framework, optional `cpu_addr_fixup`, and exported PM ops consumed by the platform glue.
- Risks/study notes: `cdns_pcie_init_phy()` creates stateless device links to PHY devices and manually unwinds them on error, so lifetime pairing matters. Address-sized read/write helpers warn on misalignment and emulate sub-dword accesses through 32-bit RMW.

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence.h`
- Purpose: primary Cadence internal API and shared data model.
- Important symbols: `struct cdns_pcie`, `struct cdns_pcie_rc`, `struct cdns_pcie_ep`, `struct cdns_plat_pcie_of_data`, `struct cdns_pcie_ops`, register-bank enum, accessor inlines, and build-conditional prototypes/stubs for host/EP/HPA helpers.
- Dependencies/integration: centralizes both LGA and HPA register headers, per-platform register-bank offsets, PHY tracking, and role-specific state like `avail_ib_bar`, EP outbound mappings, and quirk flags.
- Risks/study notes: many behaviors are encoded as inline helpers rather than function calls, so this header is operational code, not just declarations. `cdns_reg_bank_to_off()` assumes `pcie->cdns_pcie_reg_offsets` is valid for HPA users; non-HPA users should avoid those helpers.

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-sg2042.c`
- Purpose: Sophgo SG2042 host-mode Cadence wrapper with custom root/child config access rules.
- Important symbols: `sg2042_pcie_root_ops`, `sg2042_pcie_child_ops`, `sg2042_pcie_probe()`, suspend/resume PM ops, and the DT match entry `"sophgo,sg2042-pcie-host"`.
- Dependencies/integration: uses generic Cadence host setup but overrides `bridge->ops` and `bridge->child_ops` so root-bus accesses go through 32-bit-only helpers while downstream devices use normal byte/word/dword accessors.
- Risks/study notes: the split root-vs-child ops are the key hardware quirk. Probe also forces ASPM L0s/L1 quirks off through `rc->quirk_broken_aspm_l0s/l1`, so link capability exposure is intentionally reduced.

## `sources/bpf-next/drivers/pci/controller/dwc/Kconfig`
- Purpose: top-level menu for DesignWare-based PCIe controller drivers.
- Important configuration: common toggles `PCIE_DW`, `PCIE_DW_HOST`, `PCIE_DW_EP`, `PCIE_DW_DEBUGFS`, then many SoC wrappers such as `PCIE_AL`, `PCI_MESON`, `PCI_IMX6_*`, `PCI_LAYERSCAPE*`, `PCIE_QCOM*`, `PCIE_TEGRA194*`, `PCIE_STM32_*`, `PCI_KEYSTONE_*`, and others.
- Dependencies/integration: most host drivers depend on `PCI_MSI` and select `PCIE_DW_HOST`; endpoint variants depend on `PCI_ENDPOINT` and select `PCIE_DW_EP`. Some also pull in shared infrastructure like `PCI_HOST_COMMON`, `IRQ_MSI_LIB`, `REGMAP_MMIO`, or `PCI_PWRCTRL_GENERIC`.
- Risks/study notes: this file shows how broadly the DW core is reused. `PCIE_DW_DEBUGFS` is conditional on either host or endpoint support being enabled, indicating the debugfs layer sits atop shared core state rather than a single glue driver.
