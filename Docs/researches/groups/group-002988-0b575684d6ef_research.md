## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-usb.c`
- Purpose: legacy Rockchip USB2 PHY provider for rk3066a/rk3188/rk3288, with optional early USB-to-UART bypass mode.
- Important symbols: `struct rockchip_usb_phy`, `struct rockchip_usb_phy_pdata`, `rockchip_usb_phy_init()`, `rockchip_usb_phy_probe()`, custom fixed-rate `clk480m` ops, and SoC tables `rk3066a_pdata`/`rk3188_pdata`/`rk3288_pdata`.
- Configuration/register model: programs GRF/syscon-backed UOC registers (`UOC_CON0/2/3`) via `regmap_write()` using write-mask helpers like `FIELD_PREP_WM16`; child DT nodes must provide `reg`, optional `phy-reset`, optional `phyclk`, optional `vbus`.
- Dependencies: generic PHY framework, common clock framework, regulator API, reset API, syscon/regmap, DT matching.
- Integration role: exports one PHY per child node and, when not in UART mode, registers a child clock provider for the PHY’s 480 MHz PLL so USB consumers can gate analog power through clock enable/disable.
- Risks: `rockchip_init_usb_uart_common()` writes `UOC_CON3` without adding `regoffs`, which looks asymmetric with the earlier register writes and is easy to audit against hardware docs; power-on enables `vbus` before `clk_prepare_enable()`, but a later clock-enable failure does not roll `vbus` back.
- Study notes: UART bypass is only compiled into built-in kernels (`#ifndef MODULE`) and is triggered by early boot param `rockchip.usb_uart`.

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-usbdp.c`
- Purpose: Rockchip Samsung-IP combo PHY driver for USB3 + DisplayPort over dedicated wiring or Type-C alternate mode, targeting RK3576/RK3588 class hardware.
- Important symbols: `struct rk_udphy`, `struct rk_udphy_cfg`, `rk_udphy_init()`, `rk_udphy_power_on()/off()`, `rk_udphy_dp_phy_configure()`, Type-C callbacks `rk_udphy_orien_sw_set()` and `rk_udphy_typec_mux_set()`.
- Configuration/register model: large PMA/GRF programming model with hard-coded init/refclk sequences, lane mux tables, per-link-rate DP TX drive tables, and GRF write-mask encoding via `RK_UDPHY_GEN_GRF_REG`.
- Dependencies: generic PHY, regmap/syscon, bulk clock/reset APIs, GPIO descriptors for SBU steering, Type-C switch/mux APIs, USB/DP configure opts.
- Integration role: exposes two logical PHYs (`PHY_TYPE_USB3`, `PHY_TYPE_DP`) from one hardware block, arbitrates shared resets/clocks, and adapts routing based on DT lane mux or live Type-C state.
- Risks: state machine is subtle (`mode`, `status`, `mode_change`, `dp_in_use`, `flip`) and easy to regress; unsupported requested modes only log and return success; `rk_udphy_status_check()` defers probe on LCPLL lock failure as a workaround, indicating unresolved bring-up fragility.
- Study notes: DT can fully pin lane mapping via `rockchip,dp-lane-mux`, otherwise Type-C policy drives defaults; `maximum-speed` can force HS-only behavior by disabling USB3 port use.

## `sources/bpf-next/drivers/phy/samsung/Kconfig`
- Purpose: build-time selection surface for Samsung PHY drivers across DP, MIPI, PCIe, UFS, USB2, USB DRD, and SATA.
- Important symbols/config: `PHY_EXYNOS_DP_VIDEO`, `PHY_EXYNOS_MIPI_VIDEO`, `PHY_SAMSUNG_USB2`, `PHY_EXYNOS5_USBDRD`, `PHY_SAMSUNG_UFS`, and SoC-specific hidden booleans such as `PHY_EXYNOS4210_USB2`.
- Dependencies: mostly `OF`, `HAS_IOMEM`, specific controller drivers, `ARCH_EXYNOS`/`ARCH_S5PV210`, plus `GENERIC_PHY`, `MFD_SYSCON`, and bus helpers selected automatically.
- Integration role: controls which objects in `drivers/phy/samsung/Makefile` are built and which SoC support blocks are compiled into multi-SoC drivers.
- Risks: `PHY_EXYNOS5_USBDRD` includes the tautological `depends on TYPEC || !TYPEC`, which has no filtering effect; USB2 support breadth is split across hidden config booleans, so build coverage depends on correct SoC symbols.
- Study notes: only `PHY_EXYNOS_PCIE` is `bool`; most others are `tristate`, so module/built-in behavior differs across drivers.

## `sources/bpf-next/drivers/phy/samsung/Makefile`
- Purpose: maps Kconfig symbols to concrete Samsung PHY driver objects.
- Important symbols/config: composite objects `phy-exynos-ufs.o` and `phy-exynos-usb2.o` aggregate SoC-specific sources; single-file drivers are wired directly with `obj-$()`.
- Dependencies: driven entirely by Kconfig symbols from the sibling `Kconfig`.
- Integration role: centralizes which per-SoC calibration/config files are linked into the shared UFS and USB2 drivers.
- Risks: USB2 and UFS support are split between common frontends and SoC data files, so missing a `phy-*-y += ...` line would silently drop runtime support even if the frontend driver builds.
- Study notes: `phy-exynos-usb2.o` is a stitched object made from `phy-samsung-usb2.o` plus selected SoC backends; UFS uses the same pattern.

## `sources/bpf-next/drivers/phy/samsung/phy-exynos-dp-video.c`
- Purpose: minimal Exynos DP video PHY power-isolation toggler.
- Important symbols: `struct exynos_dp_video_phy`, SoC data `exynos5250_dp_video_phy` and `exynos5420_dp_video_phy`, `exynos_dp_video_phy_power_on()/off()`.
- Configuration/register model: only one PMU/syscon offset per SoC (`EXYNOS5_DPTX_PHY_CONTROL` or `EXYNOS5420_DPTX_PHY_CONTROL`), toggling `EXYNOS4_PHY_ENABLE`.
- Dependencies: generic PHY, regmap/syscon, DT matching.
- Integration role: provides a simple PHY handle to DP controller code; no clocking, reset, or tuning logic lives here.
- Risks: assumes parent PMU syscon or fallback phandle exists; no additional sequencing or status checks are performed.
- Study notes: this file is effectively a thin wrapper around PMU bit control, with SoC variance isolated to one offset field.

## `sources/bpf-next/drivers/phy/samsung/phy-exynos-mipi-video.c`
- Purpose: shared Exynos/S5PV210 MIPI CSI/DSI PHY driver with per-SoC regmap/register descriptions.
- Important symbols: `struct mipi_phy_device_desc`, `struct exynos_mipi_video_phy`, `__set_phy_state()`, `exynos_mipi_video_phy_xlate()`, SoC descriptors for s5pv210/exynos5420/exynos5433/exynos7870.
- Configuration/register model: each PHY instance defines enable and reset register/mask pairs plus an optional coupled PHY ID, allowing shared-power and split-reset behavior across camera/display domains.
- Dependencies: generic PHY, regmap/syscon, spinlocks, Exynos PMU/sysreg headers.
- Integration role: exposes multiple PHYs from one device node via phandle args indexing, coordinating shared power rails and resets between coupled CSIS/DSIM pairs.
- Risks: logic relies on `phy->power_count` of the coupled PHY while under a spinlock; this is compact but tightly coupled to PHY core semantics and hard to reason about during concurrent power transitions.
- Study notes: newer SoCs move reset bits out of PMU into DISP/CAM sysregs, which is why the driver carries multiple regmaps per instance.

## `sources/bpf-next/drivers/phy/samsung/phy-exynos-pcie.c`
- Purpose: Exynos5433 PCIe PHY init/exit routine provider.
- Important symbols: `struct exynos_pcie_phy`, `exynos5433_pcie_phy_init()`, `exynos5433_pcie_phy_exit()`, many FSYS/PMU reset and refclk bits.
- Configuration/register model: mixes regmap-based PMU/FSYS sequencing with direct MMIO writes to PHY tuning registers via `exynos_pcie_phy_writel()`.
- Dependencies: generic PHY, syscon/regmap, MMIO resource mapping, DT phandles for PMU and FSYS sysregs.
- Integration role: supplies one PHY to the PCIe controller and performs fixed register programming for refclk, resets, jitter tuning, and bandgap/power settings.
- Risks: heavily magic-number based tuning sequence with no status polling; supports only `samsung,exynos5433-pcie-phy`.
- Study notes: registered as `builtin_platform_driver`, not a loadable module, matching early platform bring-up expectations.

## `sources/bpf-next/drivers/phy/samsung/phy-exynos4210-usb2.c`
- Purpose: Exynos4210 backend for the shared Samsung USB2 PHY framework.
- Important symbols: `exynos4210_rate_to_clk()`, `exynos4210_isol()`, `exynos4210_phy_pwr()`, `exynos4210_usb2_phy_config`.
- Configuration/register model: direct MMIO control of PHY power/clock/reset registers plus PMU isolation bits; exposes four logical PHYs: device, host, hsic0, hsic1.
- Dependencies: shared header `phy-samsung-usb2.h`, generic PHY framework via the common driver, regmap for PMU isolation.
- Integration role: supplies SoC-specific power-on/off callbacks and refclk encoding to the common Samsung USB2 frontend.
- Risks: host path writes `UPHY1CON` with raw boolean `on`, which is concise but hides register semantics; no reference counting here, so higher-level coordination must come from the common driver.
- Study notes: power-on order is explicitly “power then de-isolate,” opposite of some other backends.

## `sources/bpf-next/drivers/phy/samsung/phy-exynos4x12-usb2.c`
- Purpose: Exynos4x12/Exynos3250 USB2 PHY backend with mode-switch and shared-resource coordination.
- Important symbols: `exynos4x12_setup_clk()`, `exynos4x12_power_on()/off()`, `exynos3250_usb2_phy_config`, `exynos4x12_usb2_phy_config`.
- Configuration/register model: direct register programming for OTG/host/HSIC PHYs plus PMU isolation; uses per-instance `ext_cnt`/`int_cnt` counters from the shared driver to manage shared dependencies between device/host/HSIC blocks.
- Dependencies: shared Samsung USB2 framework, PMU/sysreg regmaps, MMIO.
- Integration role: more complex than Exynos4210 because host and HSIC PHYs implicitly require device/host blocks and optional device/host mode switching in sysreg.
- Risks: counter-based dependency management is subtle; the file documents hardware-vs-manual reset bit mismatches, so accidental cleanup based on TRM alone would likely break real hardware.
- Study notes: `exynos3250_usb2_phy_config` only exposes one PHY and enables `has_refclk_sel`, while the broader Exynos4x12 config exposes all four PHY roles.

## `sources/bpf-next/drivers/phy/samsung/phy-exynos5-usbdrd.c`
- Purpose: large multi-SoC Samsung USB DRD PHY driver spanning Exynos5, Exynos7870/850/990, Exynos2200, GS101, and ExynosAutoV920 variants.
- Important symbols: `struct exynos5_usbdrd_phy`, `struct exynos5_usbdrd_phy_drvdata`, per-SoC `phy_cfg_*` tables, `exynos5_usbdrd_phy_probe()`, multiple `phy_ops` sets, CR-port helpers, Type-C orientation support, and tune tables (`exynos7870_tunes`, `gs101_tunes`, etc.).
- Configuration/register model: combines MMIO regions (`phy`, optional `pcs`, optional `pma`), PMU isolation bits, bulk clocks, bulk regulators, and many SoC-specific init/power/tuning sequences; reference clock selection is derived from the `ref` core clock.
- Dependencies: generic PHY, bulk clock/regulator APIs, syscon/regmap, Type-C switch, optional secondary PHY lookup (`hs_phy`), DT `reg-names`/`phy-names`/`orientation-switch`.
- Integration role: this is the main USB3/DRD PHY frontend for many Samsung SoCs, creating one or two PHY handles (`UTMI`, `PIPE3`) and dispatching all bring-up details through drvdata hooks and tuning tables.
- Risks: code paths differ substantially by SoC and by PHY role; probe always creates `EXYNOS5_DRDPHYS_NUM` PHY objects even when the matched `phy_cfg` array visibly contains one entry, so correctness depends on how consumers index them; many sequences use fixed delays and magic register values with little runtime validation.
- Study notes: GS101 and ExynosAutoV920 paths are effectively separate sub-drivers living in the same file; the Type-C orientation callback also mutates UTMI VBUS-valid forcing, not just lane orientation.

## `sources/bpf-next/drivers/phy/samsung/phy-exynos5250-sata.c`
- Purpose: Exynos5250 SATA SerDes/PHY driver with an external I2C-tuned analog block.
- Important symbols: `struct exynos_sata_phy`, `exynos_sata_phy_init()`, `wait_for_reg_status()`, PMU control bit `EXYNOS5_SATAPHY_PMU_ENABLE`.
- Configuration/register model: powers PHY via PMU syscon, resets and tunes SATA MMIO registers, sends a fixed two-byte I2C command (`0x3a, 0x0b`), then polls PLL lock in `PHSATA_STATM`.
- Dependencies: generic PHY, syscon/regmap, platform MMIO, I2C client lookup by phandle, dedicated `sata_phyctrl` clock.
- Integration role: provides one SATA PHY object to the SATA host driver and performs full analog bring-up during `.init`.
- Risks: poll helper is busy-loop based on jiffies with no sleep; I2C tuning is opaque and fixed; probe takes a device reference to the I2C client and only drops it on some failure paths.
- Study notes: unlike most PHY drivers here, `power_on()`/`power_off()` only toggle PMU enable, while the real sequencing lives in `.init`.

## `sources/bpf-next/drivers/phy/samsung/phy-exynos5250-usb2.c`
- Purpose: Exynos5250/5420 USB2 PHY backend for the shared Samsung USB2 frontend.
- Important symbols: `exynos5250_rate_to_clk()`, `exynos5250_isol()`, `exynos5250_power_on()/off()`, config exports `exynos5250_usb2_phy_config` and `exynos5420_usb2_phy_config`.
- Configuration/register model: separate host, OTG, and HSIC control blocks; manipulates mode-switch sysreg, host/OTG reset/clock fields, EHCI burst settings, and HSIC refclk dividers.
- Dependencies: common Samsung USB2 driver/header, PMU/sysreg regmaps, MMIO.
- Integration role: supplies the SoC-specific callbacks for device/host/HSIC power control and distinguishes Exynos5250 vs Exynos5420 isolation offsets and exposed PHY count.
- Risks: many paths duplicate OTG setup between device and host cases; raw magic bits are used for OHCI configuration and HSIC clock divider selection without symbolic explanation.
- Study notes: Exynos5420 reuses the same backend logic but exposes only host + one HSIC PHY in its config table.

## `sources/bpf-next/drivers/phy/samsung/phy-exynos7-ufs.c`
- Purpose: Exynos7-specific calibration data and metadata for the shared Samsung UFS PHY driver.
- Important symbols/config: `exynos7_pre_init_cfg`, `exynos7_pre_pwr_hs_cfg`, `exynos7_post_pwr_hs_cfg`, exported `exynos7_ufs_phy`.
- Dependencies: only `phy-samsung-ufs.h`; runtime logic lives in `phy-samsung-ufs.c`.
- Integration role: declares PMU isolation bit location, required clocks, CDR lock status offset, and calibration sequences keyed by PHY state.
- Risks: calibration values are opaque table data; comments note ordering requirements for some registers, so reordering entries would be unsafe.
- Study notes: uses the generic `samsung_ufs_phy_wait_for_lock_acq()` for post-HS CDR lock handling.

## `sources/bpf-next/drivers/phy/samsung/phy-exynosautov9-ufs.c`
- Purpose: ExynosAuto v9 UFS PHY data tables for the shared Samsung UFS frontend.
- Important symbols/config: `PHY_TRSV_REG_CFG_AUTOV9`, `exynosautov9_pre_init_cfg`, `exynosautov9_pre_pwr_hs_cfg`, exported `exynosautov9_ufs_phy`.
- Dependencies: `phy-samsung-ufs.h`.
- Integration role: provides lane-offset-aware transceiver programming, one `ref_clk`, PMU isolation metadata, and generic CDR wait function hookup.
- Risks: no post-HS config table is provided, so all post-power-mode behavior depends on shared generic handling plus earlier tables.
- Study notes: the custom macro bakes a `0x50` lane offset, which is the main hardware layout difference vs earlier Exynos UFS PHYs.

## `sources/bpf-next/drivers/phy/samsung/phy-exynosautov920-ufs.c`
- Purpose: ExynosAuto v920 UFS PHY data plus a custom CDR lock recovery routine.
- Important symbols/config: `PHY_TRSV_REG_CFG_AUTOV920`, `exynosautov920_pre_init_cfg`, `exynosautov920_pre_pwr_hs_cfg`, `exynosautov920_ufs_phy_wait_cdr_lock()`, exported `exynosautov920_ufs_phy`.
- Dependencies: `phy-samsung-ufs.h`, direct MMIO polling/delay via helpers used by the shared frontend.
- Integration role: augments the generic UFS PHY state machine with a SoC-specific post-HS routine that toggles CDR enable registers until lock is observed.
- Risks: retry loop is fixed at `100 * 2 * 40us` plus config writes; if timing margins change, failures become hard timeouts with minimal diagnostics.
- Study notes: unlike the generic lock helper, this one reads a dedicated PMA lock register per lane and applies corrective writes on failure.

## `sources/bpf-next/drivers/phy/samsung/phy-fsd-ufs.c`
- Purpose: FSD SoC UFS PHY table-only backend.
- Important symbols/config: `fsd_pre_init_cfg`, empty HS/post-HS tables, exported `fsd_ufs_phy`.
- Dependencies: `phy-samsung-ufs.h`.
- Integration role: plugs FSD-specific PMU isolation offset, clock list, and lock-status offset into the shared Samsung UFS driver.
- Risks: empty HS/post-HS tables mean all higher-speed behavior relies on generic lock waiting and whatever pre-init already established.
- Study notes: structurally very close to `phy-exynos7-ufs.c`, suggesting related hardware programming models.

## `sources/bpf-next/drivers/phy/samsung/phy-gs101-ufs.c`
- Purpose: GS101/Tensor-specific UFS PHY tables with custom calibration and hibern8 handling.
- Important symbols/config: `PHY_TRSV_REG_CFG_GS101`, pre-init/pre-HS/post-HS tables, hibern8 tables, `gs101_phy_wait_for_calibration()`, `gs101_phy_wait_for_cdr_lock()`, exported `tensor_gs101_ufs_phy`.
- Dependencies: `phy-samsung-ufs.h` and shared frontend logic.
- Integration role: extends the common UFS state machine with both calibration wait logic and hibern8 enter/exit reprogramming specific to GS101 PMA layout.
- Risks: `tensor_gs101_pre_pwr_hs_config[]` as shown has no `END_UFS_PHY_CFG` terminator, which is notable because the shared code iterates until `cfg->id == 0`; if this is not truncated in the prompt, it is a high-risk table-walk bug.
- Study notes: lock recovery explicitly toggles RX CDR override bits per lane, similar in spirit to the AutoV920 backend but with different status bits.

## `sources/bpf-next/drivers/phy/samsung/phy-s5pv210-usb2.c`
- Purpose: S5PV210 USB2 backend for the shared Samsung USB2 driver.
- Important symbols: `s5pv210_rate_to_clk()`, `s5pv210_isol()`, `s5pv210_phy_pwr()`, `s5pv210_usb2_phy_config`.
- Configuration/register model: simple device/host split with PMU isolation bits and a small set of power/reset/clock registers.
- Dependencies: common Samsung USB2 framework, MMIO, PMU regmap.
- Integration role: provides the oldest/simplest Samsung USB2 implementation in this subset, exporting two PHYs only.
- Risks: no internal refcounting or dependency coordination; correctness relies on the common wrapper and consumers not conflicting device/host usage.
- Study notes: unlike later Exynos backends, there is no mode-switch sysreg or HSIC support.

## `sources/bpf-next/drivers/phy/samsung/phy-samsung-ufs.c`
- Purpose: shared Samsung UFS PHY frontend implementing the generic PHY ops, calibration state machine, clock handling, PMU isolation, and DT probe.
- Important symbols: `struct samsung_ufs_phy`, `samsung_ufs_phy_calibrate()`, `samsung_ufs_phy_wait_for_lock_acq()`, `samsung_ufs_phy_notify_state()`, `samsung_ufs_phy_probe()`, `samsung_ufs_phy_ops`.
- Configuration/register model: consumes SoC-specific `samsung_ufs_phy_drvdata` tables and calibration arrays, writing PMA registers lane-by-lane and advancing through `CFG_PRE_INIT -> CFG_POST_INIT -> CFG_PRE_PWR_HS -> CFG_POST_PWR_HS`.
- Dependencies: generic PHY, bulk clocks, syscon/regmap, DT-compatible match data, helper macros from `phy-samsung-ufs.h`.
- Integration role: all SoC-specific UFS files in this subset are pure data providers for this driver; probe maps PMA, resolves PMU syscon, gets clocks, creates one PHY, and registers it.
- Risks: `samsung_ufs_phy_config()` only writes transceiver registers for lane 1 and ignores higher lane counts entirely; calibration table entries carry a `desc` field, but this file never filters by power mode/series/gear, so all visible configs are applied unconditionally within a state.
- Study notes: hibern8 enter/exit support is optional and driven through `.notify_phystate`, separate from the main four-state calibration cycle.

## `sources/bpf-next/drivers/phy/samsung/phy-samsung-ufs.h`
- Purpose: shared Samsung UFS PHY ABI/header defining calibration table formats, power-mode descriptors, helper macros, core structs, and exported SoC drvdata declarations.
- Important symbols: `struct samsung_ufs_phy_cfg`, `struct samsung_ufs_phy_drvdata`, `struct samsung_ufs_phy`, macros `PHY_COMN_REG_CFG`, `PHY_TRSV_REG_CFG_OFFSET`, `PWR_MODE_*`, and inline `samsung_ufs_phy_ctrl_isol()`.
- Dependencies: generic PHY types and regmap; consumed by the shared frontend and all SoC-specific UFS files.
- Integration role: establishes the contract between table-only SoC backends and `phy-samsung-ufs.c`, including optional hooks `wait_for_cal` and `wait_for_cdr`.
- Risks: header exposes power-mode encoding machinery (`desc`, `PWR_MODE_*`) that the visible frontend does not currently interpret, which can mislead readers into assuming state+mode filtering exists here.
- Study notes: `CFG_TAG_MAX` covers the four main calibration states, while hibern8 notifications use separate indices `CFG_POST_HIBERN8_ENTER` and `CFG_PRE_HIBERN8_EXIT`.
