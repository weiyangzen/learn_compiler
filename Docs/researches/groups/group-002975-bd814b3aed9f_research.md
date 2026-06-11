## `sources/bpf-next/drivers/phy/cadence/phy-cadence-torrent.c`
Purpose: monolithic Linux PHY driver for Cadence Torrent SD0801/SD0805 SERDES, covering DisplayPort, PCIe, USB3, SGMII, QSGMII, USXGMII, XAUI, plus TI J721E/J7200 variants. It combines runtime PHY ops, clock-provider support, DT parsing, reset/clock sequencing, and a very large protocol/refclk/SSC register-programming database.

Important symbols/configuration: `struct cdns_torrent_phy` is the global device state; `struct cdns_torrent_inst` is per-link/per-subnode state; `struct cdns_torrent_data` and the many `cdns_torrent_vals_entry` tables are the real hardware configuration source. `CDNS_TORRENT_KEY(...)` indexes tables by refclk0/refclk1/protocol pair/SSC mode. DP has separate imperative logic (`cdns_torrent_dp_*`) for PLL choice, rate changes, lane count, power states, SSC, and voltage swing/pre-emphasis (`vltg_coeff`). Three output clocks are exported through common clock framework: derived refclk, received refclk, refclk driver mux.

Dependencies: Linux generic PHY framework, regmap/regmap-field, reset framework, common clock framework, OF child nodes and `dt-bindings/phy/phy-cadence.h`. The driver needs two MMIO regions for DP setups and one for the SERDES block, plus reset controls and one or two reference clocks.

Integration role: `probe` builds regmaps for common/lane blocks, allocates PHY instances from `phy` child nodes, parses properties like `cdns,phy-type`, `cdns,num-lanes`, `cdns,ssc-mode`, `cdns,max-bit-rate`, and registers both PHY provider and clock provider. Single-link init programs register tables in `phy_init`; multilink setups are front-loaded in `cdns_torrent_phy_configure_multilink()` before deasserting resets.

Risks: table-driven behavior is brittle; missing or mismatched `CDNS_TORRENT_KEY` entries silently skip programming because lookup returns `NULL`. DP sequencing is timing-sensitive with many polls/delays and separate behavior for 19.2/25/100 MHz refclks. Multilink mutates `phy_type` temporarily to `TYPE_PCIE_ML`; suspend/resume correctness depends on restoring it. There are many hardware-magic register constants with little abstraction, so variant extension is high-risk.

Study notes: read in this order: `probe`/DT parsing, regmap/regfield init, `phy_init` and multilink configure paths, then the DP-specific state machine (`*_set_lanes`, `*_set_rate`, `*_configure_rate`). Treat the large register arrays as firmware-like tuning data rather than general logic.

## `sources/bpf-next/drivers/phy/canaan/Kconfig`
Purpose: introduces build-time option `PHY_CANAAN_USB` for the Canaan K230 USB2 PHY driver.

Important symbols/configuration: `config PHY_CANAAN_USB` is `tristate`, depends on `(ARCH_CANAAN || COMPILE_TEST) && OF`, and selects `GENERIC_PHY`.

Dependencies: DT-based platform description is mandatory; no `HAS_IOMEM` dependency is declared here because the driver only needs OF/platform APIs already gated by platform support.

Integration role: enables compilation and module selection of `phy-k230-usb.o`.

Risks: minimal Kconfig surface; no explicit help about dual-PHY indexing or DT binding details.

Study notes: pair with the local `Makefile` and `phy-k230-usb.c`; this option is the only entry point for the Canaan PHY subtree.

## `sources/bpf-next/drivers/phy/canaan/Makefile`
Purpose: wires the Kconfig symbol to the object file.

Important symbols/configuration: `obj-$(CONFIG_PHY_CANAAN_USB) += phy-k230-usb.o`.

Dependencies: direct dependency on `CONFIG_PHY_CANAAN_USB`.

Integration role: standard per-directory build glue.

Risks: none beyond symbol/object mismatch; currently straightforward.

Study notes: confirms there is exactly one driver in this subtree.

## `sources/bpf-next/drivers/phy/canaan/phy-k230-usb.c`
Purpose: simple USB 2.0 PHY driver for Canaan K230, exposing two PHY instances backed by one HiSysConfig MMIO region.

Important symbols/configuration: `MAX_PHYS` is 2; register layout is split into per-port test/control base offsets (`K230_USB0_*`, `K230_USB1_*`). `K230_PHY_CTL0_VAL` and `K230_PHY_CTL1_VAL` are hard-coded recommended programming values built from `FIELD_PREP()` macros. `struct k230_usb_phy_global` owns the shared base; `struct k230_usb_phy_instance` stores per-port offsets and index.

Dependencies: generic PHY framework, OF phandle translation via `devm_of_phy_provider_register`, platform MMIO mapping. No clocks/resets/regmap are used.

Integration role: `probe` maps one resource, instantiates two PHYs, and serves them through `k230_usb_phy_xlate()` using phandle argument 0/1. `power_on` writes tune values and updates pull-up/pull-down bits in `TEST_CTL3`; `power_off` clears D+/D- pulldowns.

Risks: power-off does not undo the `USB_IDPULLUP0` bit set during power-on, so state is only partially reverted. No validation of phandle arg count is shown before indexing `args->args[0]`. Initialization is entirely magic-value based with no DT override knobs.

Study notes: this is a minimal shared-controller PHY provider; the key behavior difference between instance 0 and 1 is the D+/D- pulldown handling in `k230_usb_phy_power_on()`.

## `sources/bpf-next/drivers/phy/eswin/Kconfig`
Purpose: adds build-time option for ESWIN EIC7700 SATA PHY support.

Important symbols/configuration: `config PHY_EIC7700_SATA` is `tristate`, depends on `ARCH_ESWIN || COMPILE_TEST` and `HAS_IOMEM`, and selects `GENERIC_PHY`.

Dependencies: no OF dependency is declared even though the driver is OF/platform based; that may be intentional because platform drivers can still build for COMPILE_TEST.

Integration role: enables the SATA PHY object in the ESWIN subtree.

Risks: binding expectations are only implied by the driver; Kconfig help is concise but not binding-specific.

Study notes: use with the adjacent `Makefile` and driver source.

## `sources/bpf-next/drivers/phy/eswin/Makefile`
Purpose: build glue for the ESWIN SATA PHY.

Important symbols/configuration: `obj-$(CONFIG_PHY_EIC7700_SATA) += phy-eic7700-sata.o`.

Dependencies: tied only to `CONFIG_PHY_EIC7700_SATA`.

Integration role: standard kernel directory object selection.

Risks: none visible.

Study notes: the subtree currently exposes a single PHY implementation.

## `sources/bpf-next/drivers/phy/eswin/phy-eic7700-sata.c`
Purpose: SATA PHY driver for ESWIN EIC7700, programming a small set of PHY/LOS/MPLL registers and waiting for a ready bit after reset release.

Important symbols/configuration: `struct eic7700_sata_phy` stores per-speed TX amplitude and pre-emphasis arrays, one reset, one clock, and a MMIO regmap. Default tuning constants exist for Gen1/2/3 amplitude and pre-emphasis; DT can override them with `eswin,tx-amplitude-tuning` and `eswin,tx-preemph-tuning`. `eic7700_sata_phy_init()` is the full bring-up path.

Dependencies: generic PHY, regmap-mmio, reset, clock, OF properties. The probe intentionally uses `platform_get_resource` + `devm_ioremap` instead of `devm_platform_ioremap_resource()` because the address range overlaps another driver’s claimed region.

Integration role: `probe` maps the overlapping region, creates a regmap, loads optional tuning arrays, gets `"phy"` clock and reset array, creates one PHY, and registers an OF provider. `init` enables the clock, programs several registers, deasserts reset, then polls `SATA_P0_PHY_STAT` for `SATA_P0_PHY_READY`. `exit` reasserts reset and disables the clock.

Risks: no range checking on DT tuning values before packing them into register fields. Error path after reset deassertion only disables the clock; it does not reassert reset. The overlapping-resource comment is important for integration since ownership assumptions differ from normal platform MMIO drivers.

Study notes: focus on `eic7700_sata_phy_init()` for actual hardware sequencing and on `eic7700_get_tuning_param()` for board-specific knobs.

## `sources/bpf-next/drivers/phy/freescale/Kconfig`
Purpose: Kconfig menu for multiple NXP/Freescale PHY drivers.

Important symbols/configuration: adds options for i.MX8MQ USB3, Mixel LVDS, Mixel MIPI DPHY, i.MX8M PCIe, i.MX8QM HSIO, Samsung HDMI PHY, and Layerscape Lynx 28G. Most select `GENERIC_PHY`; some also select `REGMAP_MMIO`, `GENERIC_PHY_MIPI_DPHY`, or depend on `COMMON_CLK`.

Dependencies: the first block is gated by `(ARCH_MXC && ARM64) || COMPILE_TEST`; `PHY_FSL_LYNX_28G` sits outside that block and depends on `ARCH_LAYERSCAPE || COMPILE_TEST`. The MIPI DPHY/LVDS entries require OF, and some require `HAS_IOMEM`.

Integration role: controls which objects in the Freescale PHY Makefile are built and reveals subsystem coverage in this directory.

Risks: options are broad but binding/property expectations live in source, not here.

Study notes: for this work item, the relevant symbols are `PHY_MIXEL_MIPI_DPHY` and `PHY_FSL_IMX8M_PCIE`.

## `sources/bpf-next/drivers/phy/freescale/Makefile`
Purpose: object selection for the Freescale PHY directory.

Important symbols/configuration: maps each Kconfig symbol to its driver object, including `phy-fsl-imx8-mipi-dphy.o` and `phy-fsl-imx8m-pcie.o`.

Dependencies: straightforward `obj-$(CONFIG_...)` entries.

Integration role: build glue reflecting the Kconfig menu structure.

Risks: none visible.

Study notes: confirms the two analyzed Freescale drivers are independent compilation units.

## `sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8-mipi-dphy.c`
Purpose: Mixel DPHY driver for i.MX8, supporting either pure MIPI D-PHY (i.MX8MQ) or combo LVDS/DPHY mode (i.MX8QXP) through one PHY implementation.

Important symbols/configuration: `struct mixel_dphy_priv` holds computed timing/PLL config, regmaps, ref clock, SCU IPC handle, combo/LVDS state, and PHY ID. `mixel_dphy_config_from_opts()` converts `phy_configure_opts_mipi_dphy` into PLL parameters `cm/cn/co` and lane timing registers. `mixel_dphy_configure_lvds_phy()` handles the combo path, programming LVDS pads via a syscon regmap and SCU controls. `mixel_dphy_devdata` abstracts SoC-specific register addresses and whether the PHY is combo-capable.

Dependencies: generic PHY, regmap-mmio, common clock, syscon, OF aliasing, SCU firmware IPC (`imx_sc_misc_set_control`) for combo mode, and PHY configure/validate APIs for MIPI DPHY and LVDS. Combo mode also depends on `fsl,syscon` and a `mipi-dphy` alias ID.

Integration role: `probe` maps the DPHY block, gets the `phy_ref` clock, optionally acquires LVDS syscon and SCU handle, creates one PHY, and registers a provider. Runtime behavior is mode-dependent: `set_mode()` switches SCU mode for combo hardware, `configure()` fills registers from PHY framework opts, and `power_on()` enables the ref clock then sequences PLL/DPHY or LVDS enable and lock polling.

Risks: timing/PLL math is dense and sensitive to clock rates; failures are mostly runtime validation errors. Combo-mode support is strict: combo hardware rejects MIPI mode in `set_mode()`, which is intentional per visible code but easy to misread. The code mixes `dev_get_drvdata(phy->dev.parent)` and `phy_get_drvdata(phy)` access patterns, so future refactors need care.

Study notes: read `mixel_dphy_config_from_opts()` first; it explains most of the driver’s value. Then follow `configure`, `set_mode`, and the two `power_on_*` paths. The `CM/CN/CO` macros encode vendor-specific PLL register packing.

## `sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8m-pcie.c`
Purpose: PCIe PHY driver for i.MX8MM and i.MX8MP, handling refclock pad mode, GPR control bits, resets, optional TX de-emphasis tuning, and PLL-ready polling.

Important symbols/configuration: `struct imx8_pcie_phy` stores MMIO base, ref clock, GPR regmap, resets, DT-selected `refclk_pad_mode`, optional `fsl,tx-deemph-gen1/gen2`, and `fsl,clkreq-unsupported`. `struct imx8_pcie_phy_drvdata` selects SoC-specific GPR compatible and variant. The main sequence is `imx8_pcie_phy_power_on()`.

Dependencies: generic PHY, clock framework, reset controls, MMIO polling, syscon GPR access via `syscon_regmap_lookup_by_compatible`, and DT bindings from `phy-imx8-pcie.h`.

Integration role: `probe` parses DT properties, gets the `"ref"` clock, GPR syscon, resets (`pciephy`, plus `perst` on IMX8MP), maps the PHY registers, creates the PHY, and registers an OF provider. `init/exit` only gate the reference clock; `power_on` performs the actual analog/refclock/reset sequencing and waits for `ANA_PLL_DONE`.

Risks: `imx8_pcie_phy_power_on()` unconditionally calls `reset_control_deassert(imx8_phy->perst)` even though `perst` is only acquired for IMX8MP; for IMX8MM this relies on reset APIs tolerating a `NULL` handle. The refclock pad behavior is heavily DT-driven, and wrong `fsl,refclk-pad-mode` values will misroute the clock. There is no explicit cleanup if PLL polling fails beyond returning the error.

Study notes: the critical integration surface is the interaction between PHY common registers and `IOMUXC_GPR14`. Separate the concerns: clock enable in `init`, analog/GPR sequencing in `power_on`, and board tuning via DT properties.
