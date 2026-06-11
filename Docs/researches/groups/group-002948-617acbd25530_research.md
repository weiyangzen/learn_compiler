## `sources/bpf-next/drivers/pci/controller/dwc/pcie-qcom-ep.c`
- Purpose: Qualcomm DesignWare PCIe endpoint controller driver. It wires PERST#/WAKE#, Qualcomm PARF/ELBI register programming, runtime PM, PHY/clock/interconnect control, and DWC endpoint lifecycle into a host-driven EP bring-up/shutdown flow.
- Important symbols/configuration: `struct qcom_pcie_ep` is the central state carrier; `struct qcom_pcie_ep_cfg` switches SoC behavior such as `hdma_support`, `override_no_snoop`, `disable_mhi_ram_parity_check`, and `firmware_managed`. Core entry points are `qcom_pcie_perst_deassert()` and `qcom_pcie_perst_assert()`. `pci_ops` exposes `link_up/start_link/stop_link/write_dbi2`; `pci_ep_ops` exposes IRQ raising and EPC features.
- Dependencies: Strongly depends on DWC EP helpers (`dw_pcie_ep_init*`, `dw_pcie_ep_cleanup`, `dw_pcie_ep_linkup/linkdown`), Qualcomm common tuning helpers, GPIO IRQs, runtime PM, PHY, clocks, reset controller, optional ICC path, debugfs, and DT resources (`parf`, `dbi`, `mmio`, optional `qcom,perst-regs` syscon).
- Integration role: Probe allocates a `dw_pcie`, applies optional HDMA settings, initializes DWC EP, installs global and PERST threaded IRQs, and exposes debugfs counters. PERST deassert re-enables resources, reprograms PARF/DBI state, initializes EP registers, sets MHI/MMIO mapping, and enables LTSSM; global IRQ then translates link/BME/PM/D-state events into EPC notifications.
- Risks: PERST-triggered bring-up is highly stateful and error paths are asymmetric. Firmware-managed mode skips local resource enable/disable, so platform correctness depends on firmware ownership being exact. Several register writes are magic hardware sequencing with limited validation. Global IRQ handler uses `if/else if`, so simultaneous status bits would process only the first matching condition.
- Study notes: The file is a good example of a host-driven EP controller where “start_link” only enables PERST IRQ, and real initialization is deferred until host deasserts reset. Debugfs reads transition counters from `mmio`, not `parf`.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-qcom.c`
- Purpose: Qualcomm DesignWare root-complex driver covering many IP revisions/SoCs behind a shared `qcom_pcie_ops` abstraction. It handles RC init/deinit, PERST sequencing for downstream ports, ICC/OPP bandwidth voting, PHY and reset orchestration, and a firmware-managed ECAM-only mode.
- Important symbols/configuration: `struct qcom_pcie` holds DWC state plus ports/PERST GPIO lists, ICC paths, and per-SoC config. `struct qcom_pcie_cfg` selects an ops table and quirks like `override_no_snoop`, `firmware_managed`, and `no_l0s`. Revision-specific `ops_*` tables bind resource acquisition and init sequences to DT compatibles in `qcom_pcie_match`.
- Dependencies: Depends on DWC host support, Qualcomm common equalization helpers, PHY framework, regulators, reset bulk APIs, clocks, interconnect, PM OPP, PCI power control helpers, ECAM helpers for firmware-managed mode, and DT child nodes for per-port PHY/PERST parsing.
- Integration role: `qcom_pcie_probe()` chooses between firmware-managed ECAM host bridge setup and full DWC RC setup. Full setup parses optional OPP or ICC bandwidth control, fetches revision-specific resources, discovers ports/PHYs, and calls `dw_pcie_host_init()`. Host init asserts/deasserts PERST, powers PHYs and downstream devices, applies SoC-specific PARF/DBI programming, configures optional SID translation, then hands normal enumeration to the DWC core.
- Risks: This file contains many revision-specific sequences and “working value” delays, so regressions are easy when adding compatibles. There are two performance-control paths (`icc_mem/icc_cpu` vs PM OPP) with mutually exclusive behavior; incorrect DT can silently change power/performance behavior. Port parsing supports both modern child-node layout and legacy binding, which increases compatibility but also complexity.
- Study notes: The resource unions and `qcom_pcie_ops` tables are the structure to follow. `qcom_pcie_icc_opp_update()` shows how link width/speed feeds either interconnect bandwidth or PM OPP votes after link-up.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-rcar-gen4.c`
- Purpose: Renesas R-Car Gen4 DesignWare dual-mode driver supporting both RC and EP modes, with special PHY-firmware download support for some SoCs.
- Important symbols/configuration: `struct rcar_gen4_pcie` wraps `struct dw_pcie` plus Renesas app/PHY bases. `struct rcar_gen4_pcie_drvdata` selects mode and LTSSM/common-init callbacks. RC/EP split happens through `rcar_gen4_add_dw_pcie_*()`. EP features include per-function DBI/DBI2 offsets and resizable/fixed BAR constraints.
- Dependencies: Uses DWC RC/EP helpers, runtime PM, firmware loading (`request_firmware` for `rcar_gen4_pcie.bin`), reset/clock frameworks, and optional per-SoC LTSSM control callbacks. PHY firmware logic writes raw DBI/PHY offsets from datasheet-defined sequences.
- Integration role: Probe allocates common state, maps `phy` and `app` resources, enables runtime PM, then dispatches by compatible-selected mode. Common init enables core clocks, asserts/deasserts core reset, sets device mode and bifurcation, and applies SoC-specific common tweaks. RC path disables unused BARs, enables MSI signaling, and starts DWC host init; EP path pre-inits hardware before `dw_pcie_ep_init()` and sends EPC notify after register init.
- Risks: Firmware download path relies on undocumented “magical” PHY offsets and retry loops; failures there are fatal for applicable SoCs. `rcar_gen4_pcie_ep_raise_irq()` has an unreachable trailing `return 0`, harmless but dead code. Endpoint pre-init returns `void`, so failure in `rcar_gen4_pcie_common_init()` only silently aborts later expectations.
- Study notes: This file is useful for studying a clean dual-mode split on top of DWC. The PHY firmware download helpers are the most hardware-specific and least self-describing part.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-sophgo.c`
- Purpose: Minimal Sophgo DesignWare RC driver focused on host bring-up plus custom INTx/MSI interrupt enablement.
- Important symbols/configuration: `struct sophgo_pcie` stores DWC state, APP register base, bulk clocks, and an IRQ domain for INTx. `sophgo_pcie_intx_handler()` demultiplexes controller INTx bits into Linux IRQ domain IRQs. `sophgo_pcie_disable_l0s_l1()` clears ASPM advertisement in `LNKCAP`.
- Dependencies: DWC host core, generic IRQ domain/chained IRQ APIs, bulk clock enablement, DT child `interrupt-controller` node, and APP registers `PCIE_INT_SIGNAL`/`PCIE_INT_EN`.
- Integration role: Probe maps APP registers, enables all clocks via `devm_clk_bulk_get_all_enabled()`, then calls `dw_pcie_host_init()` with a host-init callback that creates the INTx domain, chains the upstream IRQ, disables ASPM L0s/L1 advertisement, and enables controller MSI reception.
- Risks: No explicit stop/deinit path is present here; teardown relies on devm and generic DWC cleanup. INTx extraction assumes bit layout in `PCIE_INT_SIGNAL_INTX`; wrong hardware definition would misroute interrupts. Disabling ASPM by editing capability registers is a blunt compatibility workaround.
- Study notes: This is a compact example of a DWC host wrapper whose main non-generic value is interrupt plumbing rather than PHY/reset sequencing.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-spacemit-k1.c`
- Purpose: SpacemiT K1 DesignWare root-complex driver with PMU/syscon-backed reset and link control rather than dedicated PCIe controller registers alone.
- Important symbols/configuration: `struct k1_pcie` combines DWC, a PHY, link register base, and a PMU regmap plus offset. `k1_pcie_init()` performs soft reset, app clock/reset enable, vendor/device ID override, PERST timing, RC mode selection, PHY init, and ASPM L1 disable workaround. `k1_pcie_start_link()` clears PHY hold reset, enables LTSSM, and enables MSI/top-level interrupts.
- Dependencies: DWC host ops, syscon/regmap phandle `spacemit,apmu`, runtime PM without callbacks, one child root-port node for PHY lookup, reset/clock bulk arrays stored inside `dw_pcie`, and a `vpcie3v3` regulator.
- Integration role: Probe pre-holds PHY reset in PMU, enables 3.3V supply, parses the single root-port PHY, then uses `dw_pcie_host_init()` with custom host init/deinit and start/stop link callbacks. PMU bits provide PERST, LTSSM, RC/EP mode, and PHY reset control outside DBI space.
- Risks: Comments and bit semantics around PERST assertion/deassertion are slightly confusing versus active-high register naming, so polarity bugs would be easy. `k1_pcie_disable_aspm_l1()` is explicitly a workaround for observed NVMe issues, indicating unresolved interoperability. The code assumes exactly one root-port child.
- Study notes: This file is notable because much of the controller lifecycle is driven through a syscon register map rather than PCIe-local MMIO.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-spear13xx.c`
- Purpose: ST SPEAr13xx PCIe host glue driver around a DWC core, handling app-register mode/startup and MSI interrupt forwarding.
- Important symbols/configuration: `struct spear13xx_pcie` holds a separately allocated `dw_pcie`, app base, PHY, and clock. `spear13xx_pcie_start_link()` writes `app_ctrl_0` to select RC mode, enable LTSSM, misc control, and register translation. `spear13xx_pcie_host_init()` fixes the device’s Max Read Request size down to 128 bytes and overrides vendor/device IDs.
- Dependencies: DWC host core, one shared IRQ, a PHY named `pcie-phy`, one clock, and DBI access to PCIe capability registers. APP registers are modeled as `struct pcie_app_reg`.
- Integration role: Probe allocates both wrapper and DWC objects, initializes PHY and clock, optionally forces Gen1 via DT property `st,pcie-is-gen1`, requests the shared IRQ, and calls `dw_pcie_host_init()`. IRQ handler only services MSI via `dw_handle_msi_irq()` and clears app interrupt status.
- Risks: `phy_init()` return value is ignored in probe. There is no remove callback, so clock/PHY cleanup is limited to failure paths and builtin lifetime. The IRQ path uses `BUG_ON(!IS_ENABLED(CONFIG_PCI_MSI))` if MSI status appears, which is aggressive.
- Study notes: This is older-style glue code with manual `dw_pcie` allocation and relatively little lifecycle management compared with newer DWC wrappers.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-stm32-ep.c`
- Purpose: STM32MP25 PCIe endpoint driver. It is host-reset-driven: PERST GPIO changes trigger endpoint teardown/reinit, resource control, and LTSSM enable/disable.
- Important symbols/configuration: `struct stm32_pcie` holds DWC state plus syscfg regmap, reset, PHY, clock, PERST GPIO/IRQ. `stm32_pcie_perst_assert()` disables LTSSM, notifies EPC deinit, drops resources, and runtime-PM puts the device. `stm32_pcie_perst_deassert()` runtime-resumes, re-enables PHY/clock, reinitializes DWC EP registers, notifies EPC, and re-enables LTSSM.
- Dependencies: DWC EP helpers, syscon lookup by compatible `st,stm32mp25-syscfg`, `pcie-stm32.h` register definitions, runtime PM, PHY/clock/reset frameworks, and a reset GPIO used as PERST input/IRQ source.
- Integration role: Probe sets EP mode in syscfg, toggles reset control, initializes `dw_pcie_ep`, enables resources, requests the PERST threaded IRQ with `IRQ_NOAUTOEN`, and leaves link start/stop to simply enable/disable that IRQ. Endpoint register contents must be rewritten after every `phy_init()` because PHY reset clears DBI state.
- Risks: Resource lifetime is tightly coupled to host PERST behavior; missing or noisy PERST would break endpoint availability. `stm32_add_pcie_ep()` enables resources immediately, while PERST deassert path also enables them later, so understanding the initial power state matters. Only INTx and MSI are supported in `raise_irq`.
- Study notes: This is a clear example of an endpoint whose DBI programming is not persistent across PHY init, forcing explicit reprogramming on each PERST cycle.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-stm32.c`
- Purpose: STM32MP25 PCIe root-complex driver with suspend/resume support, syscfg-mediated LTSSM/mode control, GPIO PERST handling, and optional WAKE# wakeirq integration.
- Important symbols/configuration: `stm32_pcie_start_link()`/`stop_link()` only toggle `STM32MP25_PCIECR_LTSSM_EN` through syscfg. `stm32_add_pcie_port()` sets PHY mode, initializes PHY, programs RC mode in syscfg, deasserts PERST, and optionally installs a dedicated wake IRQ from child-node `wake` GPIO. Suspend/resume paths gate clock, optionally exit/re-init PHY, assert/deassert PERST, and delegate core state to `dw_pcie_suspend_noirq()`/`resume_noirq()`.
- Dependencies: DWC RC helpers, syscon lookup, `pcie-stm32.h`, PHY/clock/reset, child-node GPIOs for reset and wake, pinctrl PM states, runtime PM, and wake IRQ helpers.
- Integration role: Probe parses the first child root port for PHY/reset/wake, prepares the port, pulses controller reset, enables core clock and runtime PM, then calls `dw_pcie_host_init()`. Removal unwinds DWC host, clock, port resources, and runtime PM.
- Risks: Resume path depends on pinctrl switching before DBI access because REFCLK can be gated by CLKREQ# when no device is present. PERST GPIO is optional in parsing but `stm32_pcie_assert_perst()` assumes the descriptor exists, so caller discipline matters. Host ops struct is empty, so platform behavior is mostly encoded in generic start/stop link and PM hooks.
- Study notes: Compare this with `pcie-stm32-ep.c`; both share syscfg control but diverge in reset ownership and PM sequencing.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-stm32.h`
- Purpose: Shared STM32MP25 PCIe definitions for both RC and EP drivers.
- Important symbols/configuration: `to_stm32_pcie()` assumes `dev_get_drvdata((x)->dev)` returns the wrapper. `SYSCFG_PCIECR` is the syscfg register offset. `STM32MP25_PCIECR_TYPE_MASK`, `..._EP`, `..._RC`, and `..._LTSSM_EN` define the only mode/enable bits exposed here.
- Dependencies: Requires the wrapper struct name `stm32_pcie` in both C files and a syscfg regmap caller.
- Integration role: Centralizes shared mode-select and LTSSM bit definitions so RC and EP drivers program the same register consistently.
- Risks: Minimal, but the header has no include guard here because it is presumably kernel-internal and included once per TU.
- Study notes: This file is small but important because the STM32 drivers are mostly thin wrappers around these syscfg bits.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-tegra194-acpi.c`
- Purpose: ACPI/ECAM quirk layer for Tegra194 PCIe host controllers, providing custom config-space mapping via outbound iATU programming.
- Important symbols/configuration: `struct tegra194_pcie_ecam` stores three windows within the ECAM resource: config, iATU, and DBI. `tegra194_map_bus()` returns DBI space for bus 0 slot 0, rejects unsupported slot accesses, and programs outbound ATU region 0 for CFG0/CFG1 transactions on non-root buses.
- Dependencies: PCI ECAM core, generic config read/write, and DWC iATU register definitions/macros from `pcie-designware.h`.
- Integration role: Used by ACPI host-bridge creation to translate generic ECAM accesses into the Tegra-specific split layout where iATU and DBI live adjacent to config space.
- Risks: ATU programming happens on every mapped config access for non-root buses, so correctness depends on exclusive use and expected serialized config transactions. Only one outbound window/index is used.
- Study notes: This file is narrowly scoped: it is not a full controller driver, only the ACPI config-window implementation.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-tegra194.c`
- Purpose: Large NVIDIA Tegra194/Tegra234 DesignWare dual-mode driver supporting RC and EP modes, BPMP-managed controller/PLL state, interconnect bandwidth updates, advanced ASPM/L1SS handling, suspend/resume, EQ preset programming, and many silicon-specific workarounds.
- Important symbols/configuration: `struct tegra_pcie_dw` is the main state object; `struct tegra_pcie_dw_of_data` captures per-SoC/version quirks like `has_msix_doorbell_access_fix`, `has_sbr_reset_fix`, `has_l1ss_exit_fix`, `has_ltr_req_fix`, `disable_l1_2`, Gen4 preset vector, and `n_fts`. RC path centers on `tegra_pcie_config_controller()`, `tegra_pcie_dw_host_init()`, and `tegra_pcie_dw_start_link()`. EP path centers on PERST IRQ-driven `pex_ep_event_pex_rst_assert/deassert()`.
- Dependencies: Heavy integration with DWC RC/EP helpers, Tegra BPMP firmware (`MRQ_UPHY`), multiple PHYs, regulators, clocks, reset controls, interconnect, runtime PM, debugfs, GPIOs, pinctrl, and Tegra-specific APPL register block. It also uses PCIe extended capabilities directly for DLF, L1SS, RAS/DES counters, Gen3/Gen4 EQ, MSI-X doorbell matching, and vendor-specific behavior.
- Integration role: Probe parses DT, gets resources and PHYs, acquires BPMP and ICC, then dispatches by mode. RC mode powers/configures the controller, runs DWC host init, starts link with retry logic that can disable DLF, then enables interrupts and debugfs. EP mode initializes the EPC, installs a PERST IRQ, and lazily fully configures hardware only when host deasserts reset.
- Risks: This is highly stateful silicon code with many workaround paths and register-level assumptions. Error unwinding is complex, especially in EP PERST deassert. Some behaviors differ materially between Tegra194 and Tegra234 and between RC and EP, so matching the right `of_data` is critical. Suspend/resume has custom hot-reset/L2 logic and can disrupt endpoints if sequencing is wrong.
- Study notes: For understanding structure, read in layers: DT parse/resource acquisition, controller config/unconfig, RC flow, EP flow, then PM/interrupt/debugfs. The file is effectively a platform port of DWC plus a large amount of policy and silicon workaround logic.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-uniphier-ep.c`
- Purpose: UniPhier endpoint controller driver on top of DWC EP, with SoC-specific glue for Pro5 and NX1 hardware variants.
- Important symbols/configuration: `struct uniphier_pcie_ep_priv` stores common resources and a pointer to `struct uniphier_pcie_ep_soc_data`, which provides SoC-specific `init`, `wait`, `has_gio`, and EPC feature definitions. EP interrupt generation is custom: `uniphier_pcie_ep_raise_intx_irq()` pulses a bit for `PCL_INTX_WIDTH_USEC`, while MSI uses `PCL_APP_MSI0/1`.
- Dependencies: DWC EP core, clocks/resets, optional PHY, SoC link-glue MMIO, and variant-specific DT compatible selection. Pro5 uses separate GIO clock/reset; NX1 uses PERST and AUX power glue plus a PIPE-clock wait.
- Integration role: Probe maps the link block, acquires clocks/resets/PHY, enables platform resources, initializes DWC EP, programs registers, and notifies EPC. Link training enable/disable is simple LTSSM bit control via DWC ops.
- Risks: No remove callback is present, so teardown relies on builtin driver lifetime. Error paths after successful `uniphier_pcie_ep_enable()` do not disable hardware if later DWC init fails. IRQ support is limited to INTx/MSI, with no MSI-X capability.
- Study notes: The variant table cleanly shows how feature alignment and BAR support differ by SoC without duplicating the whole driver.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-uniphier.c`
- Purpose: UniPhier root-complex driver using DWC host core plus SoC link-glue control and a custom INTx chained IRQ domain.
- Important symbols/configuration: `struct uniphier_pcie` holds DWC state, link-glue base, clock/reset/PHY, and `intx_irq_domain`. `uniphier_pcie_init_rc()` sets RC mode, AUX power detect, PERST sequencing, and disables LTSSM until ready. `uniphier_pcie_irq_handler()` services debug status and dispatches INTx status bits through the IRQ domain.
- Dependencies: DWC host core, clock/reset/PHY, OF IRQ parsing of `legacy-interrupt-controller`, IRQ domain/chained IRQ APIs, and link glue registers for LTSSM and status.
- Integration role: Probe enables clock/reset/PHY and RC glue sequencing, assigns host ops, then calls `dw_pcie_host_init()`. Host init creates the INTx domain from the child interrupt-controller node and enables the controller’s debug/INTx interrupt masks.
- Risks: No explicit remove path, so cleanup is limited. `uniphier_pcie_host_enable()` calls `phy_init()` but never `phy_power_on()`, which may be correct for this PHY API contract but is worth checking against platform PHY implementation. INTx setup hard-fails if the child interrupt-controller node is absent.
- Study notes: Compare with the EP driver: both share similar LTSSM and glue control but diverge on interrupt model and PERST ownership.

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-visconti.c`
- Purpose: Toshiba Visconti DWC root-complex driver, with bring-up split across ULREG, SMU, and MPU register blocks.
- Important symbols/configuration: `struct visconti_pcie` contains DWC state and three MMIO regions. `visconti_pcie_host_init()` enables SMU clocks, releases resets, selects RC mode, sequences PERST, waits for PHY SRAM init/core reset release, and marks SRAM external load done. `visconti_pcie_cpu_addr_fixup()` strips `pp->io_base` from CPU addresses before outbound translation.
- Dependencies: DWC host core, platform IRQ named `intr`, three named memory resources (`ulreg`, `smu`, `mpu`), and reference/core/aux clocks. The host ops perform the actual hardware bring-up.
- Integration role: Probe only acquires resources and passes control to `dw_pcie_host_init()`. Start-link enables LTSSM, polls for L0, unmasks selected interrupts, and re-enables MPU access when link is up; stop-link reverses LTSSM and MPU state.
- Risks: Clocks are acquired but not explicitly enabled in visible code; hardware may rely on firmware or DWC core side effects, but it stands out. The address fixup is platform-specific and essential: wrong `io_base` would corrupt outbound mappings.
- Study notes: This is a concise example where most interesting logic is in host-init sequencing rather than runtime interrupt handling.

## `sources/bpf-next/drivers/pci/controller/mobiveil/Kconfig`
- Purpose: Build-time configuration menu for Mobiveil-based PCIe controller support.
- Important symbols/configuration: `PCIE_MOBIVEIL` is the common hidden base; `PCIE_MOBIVEIL_HOST` depends on `PCI_MSI`, selects `IRQ_MSI_LIB` and the common base. User-visible options are `PCIE_LAYERSCAPE_GEN4` and `PCIE_MOBIVEIL_PLAT`, each selecting `PCIE_MOBIVEIL_HOST`.
- Dependencies: Tied to `PCI`, `PCI_MSI`, OF for the platform driver, and architecture/compile-test guards.
- Integration role: Encodes that host-capable Mobiveil support is layered: common core, host layer, then platform/SoC drivers.
- Risks: Because `PCIE_MOBIVEIL` and `PCIE_MOBIVEIL_HOST` are bools without prompts, direct enablement happens only through selected front-end configs.
- Study notes: This tells you the Mobiveil subtree is host-only in the visible sources and MSI is mandatory.

## `sources/bpf-next/drivers/pci/controller/mobiveil/Makefile`
- Purpose: Object composition for the Mobiveil PCIe controller subtree.
- Important symbols/configuration: `pcie-mobiveil.o` builds with `CONFIG_PCIE_MOBIVEIL`; `pcie-mobiveil-host.o` with `CONFIG_PCIE_MOBIVEIL_HOST`; platform front-ends are `pcie-mobiveil-plat.o` and `pcie-layerscape-gen4.o`.
- Dependencies: Mirrors the Kconfig layering exactly.
- Integration role: Confirms the Layerscape Gen4 driver is a thin SoC-specific front-end atop the shared Mobiveil core/host objects.
- Risks: None in isolation.
- Study notes: Useful for locating which generic Mobiveil objects a platform driver expects to link against.

## `sources/bpf-next/drivers/pci/controller/mobiveil/pcie-layerscape-gen4.c`
- Purpose: NXP Layerscape Gen4 host driver built on the Mobiveil PCIe host core, adding link-state detection, interrupt handling, and reset/reinit logic.
- Important symbols/configuration: `struct ls_g4_pcie` extends `mobiveil_pcie` with a delayed work item and IRQ. `ls_g4_pcie_link_up()` checks PF LTSSM state for L0. `ls_g4_pcie_isr()` watches `PAB_INTP_RESET` and schedules `ls_g4_pcie_reset()`, which clears bridge bus reset, reinitializes hardware via `ls_g4_pcie_reinit_hw()`, and re-enables interrupts.
- Dependencies: Mobiveil core APIs (`mobiveil_pcie_host_probe`, `mobiveil_host_init`, CSR read/write helpers), delayed work, DT `msi-parent`, and PF/LUT MMIO offsets inside the Mobiveil address space.
- Integration role: Probe allocates a host bridge with private `ls_g4_pcie`, sets Mobiveil PAB/RP ops, initializes delayed work, invokes common Mobiveil host probe, then unmasks platform interrupts. The driver’s value is reset recovery after PAB reset events.
- Risks: Reset recovery is timing-sensitive and relies on polling `PF_INT_STAT_PABRST` plus `PAB_ACTIVITY_STAT`. If reinit fails, the delayed work simply returns without restoring interrupts. The platform driver struct only defines `.driver`, relying on `builtin_platform_driver_probe()` for probe binding.
- Study notes: This file is best read alongside shared Mobiveil host code; on its own, it mostly supplies SoC-specific link detection and reset handling rather than full host logic.
