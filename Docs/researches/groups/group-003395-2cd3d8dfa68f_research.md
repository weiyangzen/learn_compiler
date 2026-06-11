## `sources/bpf-next/drivers/ufs/host/Kconfig`
- Purpose: declares Kconfig switches for the UFS host driver family, splitting generic transport bindings (`SCSI_UFSHCD_PCI`, `SCSI_UFSHCD_PLATFORM`) from vendor/platform glue layers.
- Important configuration: most vendor drivers depend on `SCSI_UFSHCD_PLATFORM`; some add stronger gating such as `ARCH_QCOM`, `ARCH_MEDIATEK`, `RESET_CONTROLLER`, `GENERIC_MSI_IRQ`, or `OF`. `SCSI_UFS_VARIABLE_SG_ENTRY_SIZE` auto-enables for `SCSI_UFS_EXYNOS && SCSI_UFS_CRYPTO`, which matters for Exynos FMP’s larger PRDT entries.
- Integration role: this is the build-time contract that decides which objects in `drivers/ufs/host/` are compiled and which platform-specific hooks become reachable from `ufshcd` core.
- Risks: dependency expressions encode platform assumptions; e.g. AMD Versal2 is tied to `ARCH_ZYNQMP`, and wrong Kconfig selections could silently exclude required glue. `select` lines pull in PHY/reset helpers implicitly, so debugging missing runtime pieces starts here.
- Study notes: useful map for understanding the directory layout; each `config` symbol corresponds directly to one or more objects in the companion `Makefile`.

## `sources/bpf-next/drivers/ufs/host/Makefile`
- Purpose: maps Kconfig symbols to compiled objects for the UFS host subtree.
- Important symbols: generic glue is `ufshcd-pci.o` and `ufshcd-pltfrm.o`; Synopsys test-chip targets reuse shared `ufshcd-dwc.o` and `tc-dwc-g210.o`; AMD Versal2 also reuses `ufshcd-dwc.o`.
- Dependencies/integration: shows which drivers are composite builds versus single-object glue layers. Cadence, QCOM, Exynos, HiSilicon, MediaTek, Renesas, Rockchip, Spreadtrum, TI, and AMD each attach as separate modules/objects behind their Kconfig.
- Risks: shared object reuse means behavior changes in `ufshcd-dwc.o` or `tc-dwc-g210.o` affect multiple targets; build issues can surface from duplicate symbol expectations if this list drifts from Kconfig.
- Study notes: this file is the fastest way to see which implementations are “real” cores versus thin wrappers.

## `sources/bpf-next/drivers/ufs/host/cdns-pltfrm.c`
- Purpose: Cadence platform glue driver that supplies `ufs_hba_variant_ops` around the generic `ufshcd_pltfrm` flow.
- Important symbols: `cdns_ufs_host` stores 12 L4 DME attributes; `cdns_ufs_set_hclkdiv()` programs `CDNS_UFS_REG_HCLKDIV` from `core_clk`; `cdns_ufs_hibern8_notify()` snapshots/restores L4 state across hibern8; `cdns_ufs_m31_16nm_phy_initialization()` tweaks `CDNS_UFS_REG_PHY_XCFGD1`.
- Dependencies: relies on `ufshcd-pltfrm.h`, DME helpers, clock-list naming (`core_clk`), DT compatibles `cdns,ufshc` and `cdns,ufshc-m31-16nm`, and standard ufshcd PM callbacks.
- Integration role: wraps Cadence-specific pre-HCE, pre-link, PHY-init, and hibern8 handling, then delegates probe/remove/PM to the common platform framework.
- Risks: DME get/set return values are ignored when caching/restoring L4 attrs; probe assumes `of_match_node()` succeeds and dereferences `of_id->data`; `core_clk` name mismatch causes hard failure in HCLKDIV setup.
- Study notes: the visible Cadence specialization is mostly timing/state preservation rather than large register programming.

## `sources/bpf-next/drivers/ufs/host/tc-dwc-g210-pci.c`
- Purpose: PCI glue for the Synopsys G210 UFS test chip built on the DWC UFS controller.
- Important symbols: module parameter `tc_type` selects 20-bit vs 40-bit PHY setup by mutating `tc_dwc_g210_pci_hba_vops.phy_initialization`; probe uses `pcim_enable_device()`, `pcim_iomap_region()`, `ufshcd_alloc_host()`, and `ufshcd_init()`.
- Dependencies: requires shared helpers from `ufshcd-dwc.h` and `tc-dwc-g210.h`, Synopsys PCI IDs `0xB101/0xB102`, and ufshcd system/runtime PM ops.
- Integration role: thin transport binding that selects the correct PHY configuration routine and hands the rest to generic ufshcd PCI init.
- Risks: `tc_type` is mandatory and invalid values return `-EPERM`; variant ops are mutable global state, so the module parameter affects all devices uniformly; no extra validation of MMIO layout beyond BAR0 mapping.
- Study notes: useful example of the older ufshcd PCI path where the glue directly assigns `hba->vops`.

## `sources/bpf-next/drivers/ufs/host/tc-dwc-g210-pltfrm.c`
- Purpose: OF/platform equivalent of the G210 test-chip driver.
- Important symbols: two static `ufs_hba_variant_ops` select either `tc_dwc_g210_config_20_bit` or `_40_bit`; DT compatibles are `snps,g210-tc-6.00-20bit` and `snps,g210-tc-6.00-40bit`.
- Dependencies: uses `ufshcd_pltfrm_init()`/`ufshcd_pltfrm_remove()`, shared DWC link-startup notify, and standard platform PM helpers.
- Integration role: DT match data picks the PHY init recipe, then generic UFS platform initialization owns the controller lifecycle.
- Risks: probe assumes `of_match_node()` succeeds and casts away const on `.data`; behavior is entirely DT-driven, so wrong compatible means wrong PHY programming.
- Study notes: compared with the PCI glue, the type selection is static in DT rather than runtime via module parameter.

## `sources/bpf-next/drivers/ufs/host/tc-dwc-g210.c`
- Purpose: shared Synopsys G210 PHY/RMMI programming routines used by both PCI and platform glue.
- Important symbols: `tc_dwc_g210_setup_40bit_rmmi()`, `tc_dwc_g210_setup_20bit_rmmi_lane0()`, `_lane1()`, and `_20bit_rmmi()` build tables of `ufshcd_dme_attr_val`; exported entry points are `tc_dwc_g210_config_40_bit()` and `_20_bit()`.
- Dependencies: relies on DWC-specific helper `ufshcd_dwc_dme_set_attrs()`, UIC attribute macros from UniPro/DWC headers, and lane-count reads via `PA_AVAILRXDATALANES` / `PA_AVAILTXDATALANES`.
- Integration role: encapsulates vendor PHY programming so bus-specific drivers only choose which exported routine to invoke as `phy_initialization`.
- Risks: large literal attribute tables are hard to audit and easy to drift from hardware requirements; duplicate writes exist (`CFGRXCDR8`, `CFGRXOVR6` in 40-bit setup); DME failures short-circuit but higher-level callers only log generic “Configuration failed”.
- Study notes: this is ABI-relevant low-level tuning code; lane1 setup is conditional on negotiated 2-lane topology.

## `sources/bpf-next/drivers/ufs/host/tc-dwc-g210.h`
- Purpose: tiny public header for the shared G210 configuration routines.
- Important symbols: forward declaration of `struct ufs_hba` and prototypes for `tc_dwc_g210_config_40_bit()` / `_20_bit()`.
- Dependencies/integration: included by both PCI and platform glue to bind the shared PHY setup functions into their variant ops.
- Risks: minimal; the interface surface is intentionally narrow.
- Study notes: the header confirms the shared implementation boundary for the test-chip family.

## `sources/bpf-next/drivers/ufs/host/ti-j721e-ufs.c`
- Purpose: TI J721E glue layer that prepares the Cadence UFS subsystem wrapper and then populates child devices from DT.
- Important symbols: `TI_UFS_SS_CTRL` wrapper register, bits `TI_UFS_SS_RST_N_PCS` and `TI_UFS_SS_CLK_26MHZ`; `ti_j721e_ufs_probe()` determines the MPHY refclk rate and writes wrapper control state.
- Dependencies: platform resource 0 must expose the subsystem control register block; depends on runtime PM, a clock provider, and child DT nodes that likely include the actual Cadence UFS controller.
- Integration role: this is not the UFS host itself; it is a pre-host glue/wrapper driver that releases reset, records wrapper state, and instantiates subordinate devices via `of_platform_populate()`.
- Risks: only exact 26 MHz sets the clock-selection bit; other legal rates are silently accepted without explicit programming. Error paths disable PM, but successful probe leaves child population as the actual integration point.
- Study notes: the resume hook simply replays the cached register value, so persisted wrapper state is the core contract.

## `sources/bpf-next/drivers/ufs/host/ufs-amd-versal2.c`
- Purpose: AMD Versal Gen 2 platform glue on top of the DWC UFS core, with heavy PHY bring-up and firmware-assisted calibration.
- Important symbols: `ufs_versal2_host` stores resets, host clock, and per-lane ATT/CTLE calibration bytes; PHY register access is tunneled through DME in `ufs_versal2_phy_reg_write/read()`. Major flows are `ufs_versal2_phy_init()`, `ufs_versal2_setup_phy()`, `ufs_versal2_enable_phy()`, `ufs_versal2_phy_ratesel()`, and `ufs_versal2_pwr_change_notify()`.
- Dependencies: uses ZynqMP firmware calls (`zynqmp_pm_*`) for config-ready/SRAM-init/calibration, DWC-specific MIB/register macros from `ufshci-dwc.h`, reset controls `"host"` and `"phy"`, and the generic platform framework.
- Integration role: hooks PHY init into `hce_enable_notify(POST_CHANGE)`, programs DWC `HCLKDIV` during link startup, and customizes power-mode transitions including fallback to slow mode on uncalibrated parts.
- Risks: probe match data is defined but not actually consumed in `ufs_versal2_probe()`; multiple wait loops depend on firmware signals and can timeout at boot or rate change; `lane_tx` is reused for RX override loops in `pwr_change_notify()`, so asymmetric lane cases would be fragile.
- Study notes: visible design assumes firmware owns part of PHY state and Linux drives the remaining per-lane analog overrides through DME shadow registers.

## `sources/bpf-next/drivers/ufs/host/ufs-exynos.c`
- Purpose: large Samsung/Google/Tesla Exynos-family variant driver that layers SoC-specific HCI, UniPro, PHY, clock, crypto, multi-host, and power-management behavior onto ufshcd.
- Important symbols/configuration: core lifecycle is in `exynos_ufs_init/exit`, `exynos_ufs_hce_enable_notify`, `exynos_ufs_link_startup_notify`, `exynos_ufs_pwr_change_notify`, and hibern8/suspend/resume hooks. SoC specialization is data-driven through `exynos_ufs_drv_data` and `exynos_ufs_uic_attr` instances for `exynos7`, `exynosauto`, `exynosauto_vh`, `fsd`, and `gs101`. `gs101` also enables FMP via SMC and overrides PRDT format using `struct fmp_sg_entry`.
- Dependencies: depends on named MMIO संसouces `vs_hci`, `unipro`, `ufsp`, a PHY named `"ufs-phy"`, optional syscon shareability register, many UIC/DME attributes, and generic ufshcd platform PM. Crypto path depends on `CONFIG_SCSI_UFS_CRYPTO`, block crypto APIs, and ARM SMC.
- Integration role: this is the substantive implementation for Exynos-class UFS: it computes and writes PHY timing/capability attributes, negotiates power modes, controls vendor clocks/gating, sets per-request nexus/task-type bits, optionally sets up inline encryption, and selects behavior from DT compatible data.
- Risks: many DME/register writes ignore return codes, so tuning failures can be silent; `exynos_ufs_parse_dt()` mutates shared `uic_attr` structs, meaning per-device DT parsing changes static data at runtime; virtual-host path depends on mailbox protocol that is explicitly incomplete; FMP enablement is platform-sensitive and partially based on downstream-derived magic SMC sequences.
- Study notes: this file is the best example of a vendor driver using `ufs_hba_variant_ops` as a full hardware adaptation layer, not just a thin probe wrapper.

## `sources/bpf-next/drivers/ufs/host/ufs-exynos.h`
- Purpose: Exynos private ABI header defining vendor MIB offsets, timing conversion helpers, per-SoC data structures, and MMIO accessors.
- Important symbols: `struct exynos_ufs_uic_attr`, `struct exynos_ufs_drv_data`, `struct ufs_phy_time_cfg`, and `struct exynos_ufs`; option bits such as `EXYNOS_UFS_OPT_BROKEN_AUTO_CLK_CTRL`, `...USE_SW_HIBERN8_TIMER`, `...UFSPR_SECURE`; helper macros for lane iteration and vendor timing-field encoding.
- Dependencies/integration: consumed by `ufs-exynos.c` to keep SoC data tables and PHY timing logic structured; exposes `exynos_ufs_calc_time_cntr()` and inline toggles for debug/override mode.
- Risks: many macros encode bit packing of hardware timing registers, so misuse can silently corrupt PHY programming; comments already note at least one GS101 offset mismatch versus TRM.
- Study notes: most “magic numbers” in the `.c` file become understandable only with this header open.

## `sources/bpf-next/drivers/ufs/host/ufs-hisi.c`
- Purpose: HiSilicon Hixxxx platform variant driver implementing sysctrl sequencing, PHY/link setup, power-mode tuning, and suspend/resume handling.
- Important symbols: `ufs_hisi_soc_init()` and `ufs_hisi_clk_init()` bring up power, refclk, and resets through sysctrl registers; `ufs_hisi_link_startup_pre_change()` writes extensive vendor DME attributes and disables auto-hibern8/LCC; `ufs_hisi_check_hibern8()` polls MPHY TX FSM states; SoC entry points are `ufs_hi3660_init()` and `ufs_hi3670_init()` with the latter setting `UFS_HISI_CAP_PHY10nm`.
- Dependencies: relies on private sysctrl MMIO resource index 1, reset control `"rst"`, UIC attribute constants, ufshcd PM hooks, and DT compatibles `hisilicon,hi3660-ufs` / `hi3670-ufs`.
- Integration role: variant ops provide init, link-startup hooks, power negotiation, and suspend/resume, while generic `ufshcd_pltfrm_init()` owns host creation.
- Risks: many DME operations ignore individual errors; several magic MIB numbers lack symbolic names; `ufs_hisi_check_hibern8()` returns `-1` instead of a standard errno on invalid state; suspend logic differs between runtime and system PM and tracks its own `in_suspend` bit.
- Study notes: compared with Exynos/MediaTek, HiSilicon’s visible logic is narrower and more concentrated in sysctrl/reset orchestration plus one large link-startup recipe.

## `sources/bpf-next/drivers/ufs/host/ufs-hisi.h`
- Purpose: HiSilicon private header for sysctrl register layout, capability bits, and helper access macros.
- Important symbols: sysctrl register offsets such as `PHY_CLK_CTRL`, `UFS_SYSCTRL`, `UFS_DEVICE_RESET_CTRL`; capability flag `UFS_HISI_CAP_PHY10nm`; `struct ufs_hisi_host`; raw read/modify/write macros for sysctrl.
- Dependencies/integration: used exclusively by `ufs-hisi.c` to encode the board-level power/reset/clock ABI.
- Risks: macro-based RMW helpers lack barriers/locking semantics, so concurrent accesses would be fragile if ever introduced.
- Study notes: this header explains the opaque sysctrl bit twiddling in the `.c` implementation.

## `sources/bpf-next/drivers/ufs/host/ufs-mediatek-sip.h`
- Purpose: header-only wrapper around MediaTek secure monitor calls used for UFS power, reset, crypto, SRAM, MPHY, and MTCMOS control.
- Important symbols: `MTK_SIP_UFS_CONTROL`, per-command bits like `UFS_MTK_SIP_DEVICE_RESET`, `...CRYPTO_CTRL`, `...MPHY_CTRL`, `...MTCMOS_CTRL`; `struct ufs_mtk_smc_arg`; convenience macros such as `ufs_mtk_crypto_ctrl()` and `ufs_mtk_mtcmos_ctrl()`.
- Dependencies: requires MediaTek SMC service definitions and `arm_smccc_smc()`.
- Integration role: abstracts firmware-mediated hardware control for `ufs-mediatek.c`, keeping the call sites short and consistent.
- Risks: macros hide argument ordering and error handling; all return status is out-of-band in `arm_smccc_res`, so callers must remember to inspect `res.a0/a1`.
- Study notes: these calls are part of the platform ABI even though they are not normal MMIO/register accesses.

## `sources/bpf-next/drivers/ufs/host/ufs-mediatek-trace.h`
- Purpose: defines tracepoints for MediaTek UFS events and clock scaling.
- Important symbols: `TRACE_EVENT(ufs_mtk_event)` records `(type, data)` pairs; `TRACE_EVENT(ufs_mtk_clk_scale)` records clock name, direction, and rate; `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` make the header self-generating for trace infrastructure.
- Dependencies/integration: included with `CREATE_TRACE_POINTS` once in `ufs-mediatek.c`; consumers can observe runtime errors and scaling behavior via ftrace/tracefs.
- Risks: output is compact and numeric, so useful interpretation still depends on the driver’s event enums and logs.
- Study notes: tracepoints are one of the few stable observability surfaces in this subset.

## `sources/bpf-next/drivers/ufs/host/ufs-mediatek.c`
- Purpose: full MediaTek UFS platform driver implementing secure-monitor-assisted power control, PHY/reset handling, clock scaling, regulator quirks, MCQ, event tracing, and PM integration.
- Important symbols/configuration: core init path is `ufs_mtk_init()`, which sets caps/quirks, binds PHY, resets hardware, enables crypto/WB/clock scaling, initializes clocks and MCQ IRQs, and powers the MPHY. Operational hooks include `ufs_mtk_setup_clocks()`, `ufs_mtk_hce_enable_notify()`, `ufs_mtk_link_startup_notify()`, `ufs_mtk_pwr_change_notify()`, `ufs_mtk_suspend/resume()`, `ufs_mtk_fixup_dev_quirks()`, and MCQ helpers like `ufs_mtk_config_mcq()`.
- Dependencies: pulls in Secure Monitor wrappers from `ufs-mediatek-sip.h`, tracepoints from `ufs-mediatek-trace.h`, optional PHY/reset/regulator resources, DT boolean feature flags, block layer MCQ plumbing, and many ufshcd core services.
- Integration role: this is the main MTK hardware adaptation layer, not just a thin glue driver. It mediates reference clock handshakes, host/device resets, UniPro LPM/HPM transitions, vreg policy, PM QoS/clock mux scaling, device-specific quirks, and MCQ interrupt wiring.
- Risks: many platform behaviors are driven by optional DT booleans, so missing properties degrade features silently; suspend/resume returns success in some recovery paths to avoid I/O hangs, which can mask underlying faults; MCQ setup assumes up to 8 IRQs and mixes legacy/non-legacy IP version behavior; several helper paths log and continue instead of failing hard.
- Study notes: this file is dense but structured around `ufs_hba_variant_ops`; reading it alongside `ufs-mediatek.h` is necessary because many registers/states/caps are private MTK definitions.

## `sources/bpf-next/drivers/ufs/host/ufs-mediatek.h`
- Purpose: MediaTek private ABI header covering vendor registers, link/controller states, feature/capability bits, MCQ metadata, and host-private structs.
- Important symbols: register block definitions (`REG_UFS_XOUFS_CTRL`, `REG_UFS_REFCLK_CTRL`, `REG_UFS_MTK_IP_VER`, MCQ register offsets), refclk protocol bits (`REFCLK_REQUEST/ACK`), state enums (`VS_LINK_*`, `VS_HCE_*`), host caps (`UFS_MTK_CAP_*`), and structs `ufs_mtk_host`, `ufs_mtk_clk`, `ufs_mtk_crypt_cfg`, `ufs_mtk_mcq_intr_info`.
- Dependencies/integration: heavily used by `ufs-mediatek.c` for feature gating and hardware interpretation; also defines supported IP-version constants that drive compatibility branches.
- Risks: version normalization is partly software policy, so wrong constants can misclassify hardware; capability bits directly change PM, MCQ, and regulator behavior.
- Study notes: this header provides the vocabulary for almost every MTK-specific branch in the implementation.
