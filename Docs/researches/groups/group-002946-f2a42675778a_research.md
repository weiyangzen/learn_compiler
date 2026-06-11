## `sources/bpf-next/drivers/pci/controller/dwc/Makefile`
- Purpose: Kbuild manifest for Synopsys DesignWare PCIe controller glue drivers in `drivers/pci/controller/dwc`.
- Important configuration: each `obj-$(CONFIG_...) += ...` ties one SoC/feature driver to a Kconfig symbol. Core split is `pcie-designware.o`, host support, EP support, platform glue, and optional `pcie-designware-debugfs.o`.
- Integration role: this file is the dispatch point that decides which glue drivers and shared helpers are compiled into the kernel or module set.
- Notable build rules:
  - Keystone is special-cased: ARM32 uses `CONFIG_PCI_KEYSTONE` without module support, non-ARM32 uses `CONFIG_PCI_KEYSTONE_TRISTATE`.
  - `pcie-al.o` and `pcie-hisi.o` may be force-built on `ARM64` when both `CONFIG_ACPI` and `CONFIG_PCI_QUIRKS` are enabled, because their ACPI quirks must exist even when DT-specific config options are off.
- Risks/study notes: the ACPI conditional build block means feature presence is not purely controlled by the obvious driver Kconfig; review both DT and ACPI paths before assuming a driver is absent.

## `sources/bpf-next/drivers/pci/controller/dwc/pci-dra7xx.c`
- Purpose: TI DRA7xx DesignWare PCIe glue driver supporting both RC and EP modes, plus TI wrapper interrupt handling and PHY/control-register programming.
- Important symbols/configuration:
  - `struct dra7xx_pcie` holds wrapper MMIO base, PHY array, IRQ domain, optional clock, and selected `dw_pcie_device_mode`.
  - TI wrapper registers drive link state, wrapper/MSI interrupt status, device type, PHY status, INTx/MSI transmission.
  - OF match data (`struct dra7xx_pcie_of_data`) selects RC vs EP and lane-selection bit masks for different compatibles.
- Dependencies:
  - DesignWare core via `struct dw_pcie`, `dw_pcie_host_init()`, `dw_pcie_ep_init()`, MSI helpers, linkup notification.
  - DT resources `ti_conf`, `rc_dbics`/`ep_dbics`/`ep_dbics2`, PHYs named `pcie-phyN`, optional GPIO reset, syscon phandles for errata/lane-select handling.
  - Linux IRQ domain/chained IRQ infrastructure for legacy INTx multiplexed through MSI wrapper state.
- Integration role:
  - RC path initializes chained MSI/INTx handling, DBI resource, and host ops.
  - EP path initializes endpoint DBI windows, EPC features, INTx/MSI raise callbacks, and notifies endpoint controller framework.
  - Suspend/resume toggles RC MSE and powers PHYs off/on in noirq phase.
- Risks:
  - `dra7xx_pcie_handle_msi_irq()` loops up to 1000 iterations to drain wrapper status; persistent interrupt flood degrades behavior and only warns.
  - Two-lane setup falls back silently to x1 if syscon update fails.
  - Several failures after `clk_prepare_enable()` return early without explicit clock disable in probe; shutdown does disable it, but probe unwind is asymmetric.
  - Wrapper INTx handler `switch (reg)` only handles pure `MSI` or pure single/batched INTx bit patterns; mixed status combinations are not explicitly decoded.
- Study notes: key platform-specific logic is not in DesignWare DBI space but in TI wrapper registers and syscon workarounds (`ti,syscon-unaligned-access`, `ti,syscon-lane-sel`).

## `sources/bpf-next/drivers/pci/controller/dwc/pci-exynos.c`
- Purpose: Samsung Exynos host-only DesignWare glue driver with ELBI-side reset, DBI sideband access, PHY/regulator sequencing, and simple interrupt pulse clearing.
- Important symbols/configuration:
  - `struct exynos_pcie` embeds `struct dw_pcie`, bulk clocks, one PHY, and two regulators (`vdd18`, `vdd10`).
  - DBI accesses are wrapped by `exynos_pcie_sideband_dbi_[rw]_mode()` because DBI enable lives in ELBI sideband registers.
  - Own config ops override root-bus DBI reads/writes through `exynos_pci_ops`.
- Dependencies:
  - DesignWare host init/setup/wait-for-link.
  - DT PHY, all enabled clocks, and regulator bulk APIs.
  - ELBI MMIO base supplied by the generic DWC parser/resources.
- Integration role:
  - `exynos_pcie_host_init()` resets the core, powers on the PHY, deasserts reset, and enables pulse interrupts before generic RC setup proceeds.
  - Suspend/resume noirq fully powers down/up regulators and PHY, then rebuilds RC state with `dw_pcie_setup_rc()` and restarts LTSSM.
- Risks:
  - Error handling in `exynos_pcie_host_init()` ignores return values from `phy_init()`/`phy_power_on()`.
  - Resume path ignores `exynos_pcie_host_init(pp)` return value and assumes it succeeds.
  - IRQ handling only clears latched pulse bits; it does not demultiplex downstream INTx/MSI itself.
- Study notes: main platform distinction is DBI sideband gating and that the bridge’s own config space is served by custom `pci_ops`, not the default DWC accessor path.

## `sources/bpf-next/drivers/pci/controller/dwc/pci-imx6.c`
- Purpose: large multi-generation NXP/Freescale i.MX DesignWare glue driver supporting many RC/EP variants from i.MX6 through i.MX95, with extensive PHY/reset/clock/syscon quirks.
- Important symbols/configuration:
  - `enum imx_pcie_variants` plus `struct imx_pcie_drvdata` encode per-SoC behavior: mode, flags, DBI length limit, GPR offsets/masks, feature tables, and function hooks.
  - Flags drive behavior such as custom PHY programming, speed-change workaround, suspend quirks, 64-bit support, LUT support, MSI preservation, and address fixup.
  - `struct imx_pcie` aggregates DesignWare core pointer, resets, clocks, optional generic PHY, regulators, syscon/regmap, LUT shadow state, controller ID, and DT-derived TX tuning.
- Dependencies:
  - Heavy reliance on syscon/regmap GPR blocks, reset controllers, regulators, generic PHY framework, runtime PM/power domains, and DWC host/EP helpers.
  - ARM-only abort hook path via `hook_fault_code()` for platforms that raise external aborts on bad config cycles.
- Integration role:
  - Common host init sequences power/reset clocks/PHY, configure RC/EP type, manage PERST#, and hand off to DesignWare host or endpoint framework.
  - Variant tables in `drvdata[]` are the central integration map from DT compatible to hardware-specific callbacks.
  - i.MX95 adds LUT management for stream IDs and bridge callbacks `enable_device`/`disable_device`.
- Risks:
  - Very broad variant matrix makes flag/callback combinations easy to misread; behavior is data-driven rather than localized.
  - `imx_pcie_start_link()` returns success even after speed-change failure, only resetting PHY and logging; higher layers may not see a hard failure.
  - Some helper calls in EP init path (`imx_pcie_host_init(pp)`) ignore return codes.
  - Suspend/resume behavior differs substantially for `BROKEN_SUSPEND` variants and can rebuild RC state manually, including MSI/LUT restore.
- Study notes:
  - Understand this file through `drvdata[]` first; most conditionals key off flags and hooks there.
  - LUT functions are i.MX95-specific and bridge DWC PCIe, IOMMU, and MSI stream-ID plumbing.
  - The file mixes legacy non-memory-mapped PHY register protocol, generic PHY use, and serdes-regmap use depending on SoC.

## `sources/bpf-next/drivers/pci/controller/dwc/pci-keystone.c`
- Purpose: TI Keystone/AM65x DesignWare glue driver covering RC and AM654 EP support, with custom application-register programming, MSI/INTx domains, outbound window setup, and SoC-specific MRRS quirks.
- Important symbols/configuration:
  - `struct keystone_pcie` tracks DesignWare pointer, device ID, host IRQs, lane PHYs, application MMIO region, viewport count, mode, and AM6 behavior flag.
  - App registers control LTSSM, DBI overlay (`DBI_CS2`), config-cycle steering (`CFG_SETUP`), MSI status/enable banks, INTx IRQs, and error IRQs.
  - `struct ks_pcie_of_data` selects mode, DWC version, and host/EP ops from DT match data.
- Dependencies:
  - DesignWare host/EP frameworks, irqdomain/chained IRQ APIs, PHY framework, syscon/regmap for mode and ID programming, DT child nodes for `msi-interrupt-controller` and `legacy-interrupt-controller`.
  - ARM-only fault handler for platforms that abort instead of returning `0xffffffff`.
- Integration role:
  - RC path installs custom `pci_ops`, configures outbound translation windows, initializes DBI device/vendor ID, and wires MSI/INTx delivery to DWC IRQ domains.
  - AM654 EP path sets up endpoint BAR layout/page size and platform-specific INTx pulse generation.
  - Global PCI fixup clamps MRRS to 256 or 128 bytes depending on Keystone/AM654 revision.
- Risks:
  - INTx irq-chip callbacks are no-ops; masking/acking is handled at chained-parent level, so debugging requires following both layers.
  - DT child interrupt-controller nodes are effectively required for full RC interrupt support; missing nodes degrade behavior.
  - Probe cleanup manually deletes device links and powers PHYs down; error paths depend on loop index state and optional PHY presence.
- Study notes: compared with other glue drivers, this one leans heavily on application-side interrupt controllers rather than pure DWC MSI logic, and AM654 DBI2 writes require temporary DBI overlay mode.

## `sources/bpf-next/drivers/pci/controller/dwc/pci-layerscape-ep.c`
- Purpose: NXP Layerscape endpoint-mode glue driver for multiple SoCs, adding PF LUT/event handling, multi-function DBI offset support, and linkup/linkdown notifications.
- Important symbols/configuration:
  - `struct ls_pcie_ep_drvdata` supplies per-family DBI function offset and optional ops tables.
  - `struct ls_pcie_ep` stores DWC pointer, EPC feature table, IRQ, saved link capability register, endianness, and drvdata.
  - PF LUT / PME message registers are used to detect link up/down/hot reset and restore lost `PCI_EXP_LNKCAP` fields on link-up.
- Dependencies:
  - DesignWare EP framework, IRQ handler for PME events, DT `regs` resource and named `"pme"` IRQ.
  - Endianness can be switched by DT `big-endian`.
- Integration role:
  - `ls_pcie_ep_event_handler()` handles PF message events, marks config ready, restores LNKCAP, and calls `dw_pcie_ep_linkup()` / `dw_pcie_ep_linkdown()`.
  - `get_dbi_offset` enables per-function DBI windows for SoCs where functions are spaced apart.
  - EPC features are adjusted dynamically from EP function caps in `ls_pcie_ep_init()`.
- Risks:
  - `drvdata->dw_pcie_ops` exists in struct but is unused by provided match data; `pci->ops` is set from it and may end up `NULL`.
  - Probe allocates a fresh `pci_epc_features` but only explicitly sets a few fields; the rest rely on zeroed defaults and DWC common behavior.
- Study notes: link capability restore after link loss is the key non-generic behavior here; the endpoint loses initial RCW-programmed values and the driver patches them back.

## `sources/bpf-next/drivers/pci/controller/dwc/pci-layerscape.c`
- Purpose: NXP Layerscape host-mode glue driver with PF LUT access, SCFG-assisted PME/L2 handling on some SoCs, and minimal DWC RC initialization quirks.
- Important symbols/configuration:
  - `struct ls_pcie_drvdata` supplies PF LUT offset, host ops, L2 exit callback, and SCFG/PM support flags.
  - `struct ls_pcie` tracks DWC pointer, PF LUT base, optional SCFG regmap/index, and endianness.
  - Core platform tweaks: clear multifunction bit, drop most message TLPs, and force outbound non-posted error forwarding.
- Dependencies:
  - DWC host init/suspend/resume helpers.
  - Optional SCFG syscon phandle `fsl,pcie-scfg` with index arguments for LS1021A/LS1043A paths.
- Integration role:
  - Host init is lightweight: fix error response, sanitize header type, and filter MSG TLPs before generic RC init.
  - PM noirq hooks delegate to generic DWC suspend/resume, but some SoCs need custom “exit from L2” sequences using SCFG or PF LUT debug registers before resume.
- Risks:
  - Probe rejects devices unless current header type looks like a bridge; if firmware/hardware state is unexpected, the driver bails out early.
  - PM behavior is SoC-specific; missing or incorrect SCFG setup breaks PME/L2 recovery paths.
- Study notes: this file is comparatively thin; most complexity is in platform-specific turnoff/L2-exit methods rather than initial link bring-up.

## `sources/bpf-next/drivers/pci/controller/dwc/pci-meson.c`
- Purpose: Amlogic Meson host-only glue driver that sequences PHY/resets/clocks, applies payload/read-request tuning, and works around broken root-port class-code reads.
- Important symbols/configuration:
  - `struct meson_pcie` embeds `struct dw_pcie`, a separate config MMIO base, reset controls, reset GPIO, clock handles, and one PHY.
  - Uses `PCIE_CFG0` LTSSM enable and `PCIE_CFG_STATUS12` link bits from a non-DBI config block.
  - Hard-coded max payload and MRRS are both set to 256 bytes.
- Dependencies:
  - Generic PHY, reset controller, GPIO, and clock APIs.
  - DWC own-config mapping plus custom `meson_pcie_rd_own_conf()` to fabricate `PCI_CLASS_DEVICE`.
- Integration role:
  - Probe powers on PHY, asserts controller resets, enables clocks, then hands off to generic DWC host init.
  - Bridge `pci_ops` only override root-port config reads because the controller cannot program class code correctly.
- Risks:
  - No explicit remove/suspend path in the shown code; lifetime cleanup depends mainly on devm and error unwind.
  - Payload size helper silently coerces invalid sizes to 256 bytes with warning.
  - `meson_pcie_get_mems()` tolerates legacy DTs where `elbi` doubles as DBI.
- Study notes: the fabricated class-code read is the most notable quirk; consumers reading root-port config space do not see raw hardware contents.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-al.c`
- Purpose: Amazon Annapurna Labs PCIe support split into two roles: ACPI ECAM quirk support (`al_pcie_ops`) and DT-based DesignWare host glue for Alpine controllers.
- Important symbols/configuration:
  - ACPI path (`CONFIG_ACPI && CONFIG_PCI_QUIRKS`) defines `struct al_pcie_acpi`, maps root-port DBI resources, and overrides root-bus `map_bus` so only devfn 0 is reachable on the root bus.
  - DT path (`CONFIG_PCIE_AL`) defines `struct al_pcie`, controller revision detection, outbound config-target bus programming, and child bus config-space mapping.
  - Revision-dependent register offsets are selected via device-ID decode from controller registers.
- Dependencies:
  - ACPI helpers `acpi_get_rc_resources()` and generic ECAM ops.
  - DWC host init on DT path; DT resources named `"config"` and `"controller"`.
- Integration role:
  - ACPI side supplies nonstandard ECAM accessors for controllers that use generic `pci_root.c` but need DBI special handling.
  - DT side configures bus-number steering across a limited ECAM window by combining ECAM address bits with controller-side target-bus registers.
- Risks:
  - DT path assumes outbound config preparation based on bridge bus-window resources; missing bus window yields `-ENODEV`.
  - Target-bus logic caches and rewrites controller registers as bus numbers change; this is a subtle deviation from flat ECAM behavior.
- Study notes: this file is unusual because one object serves both standalone ACPI quirk logic and a full DT glue driver; the Makefile comments explain why it may be compiled even without `CONFIG_PCIE_AL`.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-amd-mdb.c`
- Purpose: AMD MDB PCIe host bridge glue driver with custom SLCR interrupt controller handling, separate event and INTx IRQ domains, and PERST# management.
- Important symbols/configuration:
  - `struct amd_mdb_pcie` embeds `struct dw_pcie`, SLCR base, IRQ domains for INTx and MDB events, optional PERST GPIO, and mapped INTx IRQ.
  - SLCR interrupt registers `AMD_MDB_TLP_IR_*_MISC` control status/mask/enable/disable for completion timeout, PME/AER-like events, and INTx assertions.
  - `intr_cause[]` names only selected event bits; those are individually mapped and requested as Linux IRQs.
- Dependencies:
  - DWC host init, IRQ domain APIs, GPIO, DT child node parsing for per-port reset GPIO fallback.
- Integration role:
  - Main event IRQ reads pending SLCR bits, dispatches them into `mdb_domain`, then clears latched status.
  - Separate INTx handler decodes asserted legacy lines from the same status register and dispatches into `intx_domain`.
  - Probe optionally finds a child `pcie*` node for reset GPIO, otherwise falls back to host-bridge GPIO.
- Risks:
  - `amd_mdb_pcie_intr_handler()` looks up irq-domain data using the Linux IRQ number passed to the handler; correctness depends on the earlier mapping/request flow remaining aligned.
  - `amd_mdb_pcie_host_ops` is empty, so all platform-specific work must happen before `dw_pcie_host_init()`.
  - Only one root port is supported by current parsing logic.
- Study notes: this driver uses IRQ domains mainly as a software demux layer over MDB SLCR event bits rather than relying on standard DWC MSI/INTx machinery.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-andes-qilai.c`
- Purpose: Andes QiLai host-only glue driver with minimal LTSSM/link handling plus post-init cache coherency programming for the platform’s IO coherence port.
- Important symbols/configuration:
  - `struct qilai_pcie` embeds `struct dw_pcie` and a separate APB base.
  - APB registers control MSI enable, LTSSM enable, and link-up status.
  - `qilai_pcie_iocp_cache_setup()` rewrites `PCIE_LOGIC_COHERENCY_CONTROL3` fields so PCIe master traffic uses write-back/read-write-allocate cache attributes.
- Dependencies:
  - DWC host init and DBI read/write helpers.
  - Runtime PM is enabled with `pm_runtime_no_callbacks()`, indicating the device is treated as already active without custom suspend/resume behavior here.
- Integration role:
  - Host init enables MSI at the APB side.
  - Host post-init programs coherent cache policy after generic RC initialization.
  - `dw_pcie_cap_set(&pcie->pci, REQ_RES)` requests resources/capability handling from the DWC core.
- Risks:
  - Very thin glue; no explicit error recovery, suspend logic, or interrupt demux beyond MSI enable.
  - Link detection uses `FIELD_GET()` on single-bit masks, which works but is atypical and worth checking when comparing with other drivers.
- Study notes: platform-specific value is mostly in coherency attribute programming, not in reset or interrupt complexity.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-armada8k.c`
- Purpose: Marvell Armada 8K host-only glue driver configuring multi-lane PHYs, controller mode, AXI cache/domain attributes, and basic INTx latch clearing.
- Important symbols/configuration:
  - `struct armada8k_pcie` tracks DWC pointer, two clocks, up to four PHY lanes, and lane count.
  - Vendor registers at `0x8000` control LTSSM, device type, link status, interrupt masks, and AXI cache/domain fields.
  - Host init sets RC mode, AxCache defaults, outer-shareable AxDomain, and enables INT A-D assertions.
- Dependencies:
  - DWC host init, generic PHY per lane, optional `"reg"` clock plus unnamed main clock.
- Integration role:
  - Probe enables clocks, maps DBI control space, initializes available PHYs, and then performs generic RC bring-up with platform host ops.
  - Interrupt handler merely clears latched controller interrupt causes; downstream device drivers handle the actual device IRQs.
- Risks:
  - `armada8k_pcie_disable_phys()` blindly iterates all four entries and calls PHY APIs even if some `phy[i]` are `NULL`; this relies on old bindings typically populating all lanes or on API tolerance not shown here.
  - PHY enable path does not unwind already-initialized earlier lanes on mid-loop failure.
- Study notes: this glue is mostly controller-side register programming; the link is considered up only when both PHY and RDLH bits are asserted.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-artpec6.c`
- Purpose: Axis ARTPEC6/7 DesignWare glue driver supporting both RC and EP modes, with syscon-backed core/PHY control and variant-specific PHY bring-up logic.
- Important symbols/configuration:
  - `struct artpec6_pcie` stores DWC pointer, syscon regmap, PHY MMIO base, variant, and selected RC/EP mode.
  - `PCIECFG`, `PCIESTAT`, `NOCCFG`, and PHY status registers implement clocking, reset, reference-clock choice, LTSSM, and PHY readiness.
  - OF match data selects `ARTPEC6` vs `ARTPEC7` and RC vs EP mode.
- Dependencies:
  - DWC host/EP frameworks, syscon phandle `axis,syscon-pcie`, and MMIO resources named `"phy"`.
- Integration role:
  - Common `dw_pcie_ops` provide address fixup and LTSSM control.
  - Host and EP init both assert/deassert core reset, initialize PHY, and wait for variant-specific PHY readiness.
  - EP mode disables device-type bits, exposes MSI-only interrupt raising, and supports linkup notifications.
- Risks:
  - `cpu_addr_fixup()` depends on current mode and subtracts `cfg0_base` or `phys_base`; wrong mode or uninitialized bases would corrupt ATU addressing.
  - PHY wait loops only log on timeout; they do not fail initialization.
  - EP cannot raise INTx by design and returns `-EINVAL`.
- Study notes: ARTPEC7 differs materially in PHY readiness logic and reference-clock selection; do not treat it as a cosmetic variant.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-designware-debugfs.c`
- Purpose: shared debugfs support for DesignWare PCIe controllers, exposing LTSSM state, RAS DES debug/error-injection/event-counter controls, and PTM debugfs integration.
- Important symbols/configuration:
  - `struct dwc_pcie_rasdes_info` stores RAS DES capability offset and a mutex protecting shadowed event-counter selector registers.
  - `err_inj_list[]` and `event_list[]` are the central user-visible debugfs catalogs for supported error injection types and event counters.
  - `dw_pcie_ptm_ops` adapts generic PTM debugfs helpers to DWC capability registers and mode-specific visibility rules.
- Dependencies:
  - Requires DWC helper functions such as `dw_pcie_find_rasdes_capability()`, `dw_pcie_get_ltssm()`, PTM capability helpers, DBI accessors, and generic PTM debugfs support.
  - Linux `debugfs`, `seq_file`, mutexes, and per-file private data allocations.
- Integration role:
  - `dwc_pcie_debugfs_init()` creates a per-controller root directory `dwc_pcie_<devname>`, optional RAS DES subtrees, `ltssm_status`, and a PTM debugfs subtree.
  - RAS DES files let users select a lane, enable counters, read counter values, and arm hardware error injection directly via DBI registers.
- Risks:
  - Many controls are raw hardware programming interfaces with minimal validation beyond field ranges; misuse can intentionally corrupt link traffic.
  - Event counter access serializes through one selector register, so concurrent users depend on `reg_event_lock`.
  - If RAS DES capability is absent, initialization silently skips that subtree by design.
- Study notes: this file is tooling/support code, not link bring-up logic; it matters for observability, validation, and ABI-like debug surface rather than runtime datapath behavior.
