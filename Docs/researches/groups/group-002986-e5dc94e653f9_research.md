## `sources/bpf-next/drivers/phy/renesas/phy-rcar-gen3-usb2.c`
- Purpose: full Renesas Gen3/RZ USB2 PHY provider with up to four logical PHY handles (`NUM_OF_PHYS`) sharing one register block, plus OTG role switching, extcon notifications, VBUS control, runtime PM, reset handling, and some SoC-specific regulator integration.
- Important symbols/config: `struct rcar_gen3_chan` is the central device state; `struct rcar_gen3_phy` tracks per-exported PHY init/power flags; `struct rcar_gen3_phy_drv_data` gates variant behavior (`no_adp_ctrl`, `init_bus`, `utmi_ctrl`, `vblvl_ctrl`, `obint_enable_bits`). The `of_match` table selects SoC quirks such as RZ/G2L ID monitoring or RZ/V2H UTMI programming.
- Dependencies/integration: uses generic PHY, extcon, regulator, reset, mux, runtime PM, and DT `dr_mode` discovery via `of_usb_get_dr_mode_by_phy()`. Exposes a PHY provider through `rcar_gen3_phy_usb2_xlate()`, creates optional sysfs `role`, and optionally registers an internal `otg-vbus-regulator`.
- Risks/study notes: state is shared across all PHY instances, so correctness depends on `spinlock`-guarded register sequencing and the `initialized`/`powered` aggregate checks. OTG behavior is highly variant-specific and mixes IRQ-driven role detection with a sysfs override path; `role_store()` rejects no-op transitions rather than silently succeeding. `pm_runtime_get_noresume()` in IRQ plus deferred `work_struct` extcon updates avoids sleeping in hard paths, but subtle ordering bugs would affect role/VBUS state.

## `sources/bpf-next/drivers/phy/renesas/phy-rcar-gen3-usb3.c`
- Purpose: minimal Renesas Gen3 USB3 PHY driver that mainly selects the reference clock source, optionally enables SSC, and forces VBUS detection.
- Important symbols/config: `struct rcar_gen3_usb3` stores MMIO base, one PHY, `ssc_range`, and booleans indicating whether `usb3s_clk` or `usb_extal` are present. `rcar_gen3_phy_usb3_select_usb_extal()` is the main init path when the external oscillator is used.
- Dependencies/integration: depends on generic PHY, DT clocks named `usb3s_clk` and `usb_extal`, runtime PM, and `renesas,ssc-range`. Registers one simple PHY provider with `of_phy_simple_xlate`.
- Risks/study notes: there is no power-off or suspend path beyond `pm_runtime_disable()` on remove, so the model assumes the hardware/consumer lifecycle is simple. Clock availability is inferred from `clk_get_rate()` after temporary enable, and unsupported SSC ranges only log an error and skip SSC programming.

## `sources/bpf-next/drivers/phy/renesas/phy-rzg3e-usb3.c`
- Purpose: RZ/G3E-specific USB3 PHY bring-up driver that performs explicit USB2 test-mode and USB3 test-mode initialization sequences, including RAM init polling and sleep/resume reinitialization.
- Important symbols/config: `struct rz_usb3` holds MMIO base, shared reset, and `skip_reinit`. `rzg3e_phy_usb2test_phy_init()` and `rzg3e_phy_usb3test_phy_init()` encode the documented register programming sequence; `readl_poll_timeout_atomic()` waits for SRAM init completion.
- Dependencies/integration: generic PHY provider plus reset control and runtime PM. Sleep PM uses `NOIRQ_SYSTEM_SLEEP_PM_OPS`, with resume fully re-running hardware init and then setting `skip_reinit` so later `phy->init` calls do not repeat it.
- Risks/study notes: the code is sequence-sensitive and register-name-light, so any silicon errata would be hard to localize. `suspend()` does `pm_runtime_put()` unconditionally and asserts reset; the design assumes runtime PM refs are balanced elsewhere and that reset loss always requires a full reinit.

## `sources/bpf-next/drivers/phy/renesas/r8a779f0-ether-serdes.c`
- Purpose: Ethernet SERDES driver for three channels on R8A779F0, exporting PHYs that can be configured for `SGMII` or `USXGMII` and later powered on to complete per-channel training/link startup.
- Important symbols/config: `struct r8a779f0_eth_serdes_drv_data` owns shared reset/MMIO and the `initialized` flag; each `struct ..._channel` stores interface mode, speed, index, and per-channel base offset. `r8a779f0_eth_serdes_hw_init()` performs one-time common init, while `r8a779f0_eth_serdes_hw_init_late()` does channel-specific mode/speed programming and link monitoring.
- Dependencies/integration: generic PHY API is used beyond plain power control, notably `.set_mode` and `.set_speed`. DT xlate chooses one of three channel PHYs. Uses reset control and runtime PM, but no explicit locking.
- Risks/study notes: the file explicitly calls the sequence “black magic”; register values are hardcoded and only loosely documented. Shared `initialized` is a plain bool with no concurrency protection, so parallel consumer init/power-on ordering could matter. `PHY_INTERFACE_MODE_GMII` is accepted in `set_mode()` but no dedicated programming path exists outside the SGMII/USXGMII switch, which is worth verifying in callers.

## `sources/bpf-next/drivers/phy/rockchip/Kconfig`
- Purpose: build-time menu for Rockchip PHY drivers across display, PCIe, USB, eMMC, MIPI, HDMI/eDP, and combo PHY blocks.
- Important symbols/config: each `config PHY_ROCKCHIP_*` controls one driver object; dependencies encode SoC scope (`ARCH_ROCKCHIP`, `COMPILE_TEST`, `OF`, `COMMON_CLK`, `EXTCON`, `TYPEC`, `HAS_IOMEM`) and select shared subsystems like `GENERIC_PHY`, `USB_COMMON`, `MFD_SYSCON`, or `GENERIC_PHY_MIPI_DPHY`.
- Dependencies/integration: directly drives object inclusion in `drivers/phy/rockchip/Makefile`; the selected symbols show which generic frameworks each driver expects.
- Risks/study notes: a few entries permit `COMPILE_TEST`, but others remain strict to `ARCH_ROCKCHIP`, so coverage differs by driver. Help text also reveals module names for some entries, useful when mapping config to runtime artifacts.

## `sources/bpf-next/drivers/phy/rockchip/Makefile`
- Purpose: maps Rockchip PHY Kconfig symbols to object files.
- Important symbols/config: each `obj-$(CONFIG_...) += ...o` line is the authoritative build linkage for this directory; it mirrors the Kconfig names one-to-one.
- Dependencies/integration: ties menu options to concrete drivers, including both simple one-file implementations and larger subsystem drivers like `phy-rockchip-inno-usb2.o` or `phy-rockchip-usbdp.o`.
- Risks/study notes: no composite objects here; every enabled symbol builds a single translation unit, so per-driver static tables and large mode tables stay self-contained.

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-dp.c`
- Purpose: simple RK3288 DisplayPort PHY driver that toggles PHY power and a 24 MHz clock via GRF syscon bits.
- Important symbols/config: `struct rockchip_dp_phy` contains the GRF regmap and `phy_24m` clock. `rockchip_set_phy_state()` is the core routine, writing `GRF_SOC_CON12` to control SIDDQ and enabling/disabling the clock.
- Dependencies/integration: requires parent syscon node, generic PHY, and one DT clock named `24m`. Probe also programs `GRF_EDP_REF_CLK_SEL_INTER` once to select the internal reference clock source.
- Risks/study notes: functionality is intentionally narrow: no runtime PM, no suspend hooks, no rate negotiation. GRF write failures are surfaced, but there is no rollback if clock enable succeeds and later users fail.

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-dphy-rx0.c`
- Purpose: RK3399 MIPI DPHY RX0 receiver driver that configures Synopsys test interface registers based on MIPI D-PHY timing/rate and enables receive lanes through GRF.
- Important symbols/config: `struct rk_dphy` stores the selected `hsfreq` and validated `phy_configure_opts_mipi_dphy`; `rk3399_mipidphy_hsfreq_ranges[]` maps lane rate to hardware config bits; `rk3399_grf_dphy_regs[]` abstracts GRF field locations. `rk_dphy_enable()` drives the test bus programming sequence.
- Dependencies/integration: generic PHY plus `.configure` for MIPI D-PHY options, bulk clocks (`dphy-ref`, `dphy-cfg`, `grf`), and parent GRF syscon. Exports a single PHY.
- Risks/study notes: `rk_dphy_configure()` treats `hsfreq == 0` as invalid, which means the first table entry’s `cfg_bit = 0x00` is effectively unusable even though the table includes it. That makes low-end rates suspicious. Otherwise the code is cleanly table-driven and separates validation from power-on.

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-emmc.c`
- Purpose: Rockchip eMMC PHY driver controlling DLL/pad calibration, drive impedance, output tap delay, and optional strobe pulldown through GRF.
- Important symbols/config: `struct rockchip_emmc_phy` carries GRF offset and DT-tunable fields (`drive-impedance-ohm`, `rockchip,enable-strobe-pulldown`, `rockchip,output-tapdelay-select`). `rockchip_emmc_phy_power()` encapsulates the DLL bring-up and polling on `CALDONE`/`DLLRDY`.
- Dependencies/integration: depends on parent GRF syscon, optional late-acquired `emmcclk`, and generic PHY lifecycle. Probe reads the child `reg` property as the per-instance GRF offset rather than an MMIO resource.
- Risks/study notes: the clock is intentionally acquired in `.init` to avoid circular probe dependencies with SDHCI. Rate-to-frequency-band selection warns for unsupported ranges but still proceeds. Polling timeouts are generous because lock time is PVT-sensitive, so failures here likely indicate either bad clocking or marginal silicon.

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-inno-csidphy.c`
- Purpose: multi-SoC Rockchip Innosilicon CSI DPHY receiver driver for camera input, with GRF lane control and per-SoC THS-settle/calibration programming.
- Important symbols/config: `struct dphy_drv_data` captures SoC layout differences (`pwrctl_offset`, `ths_settle_offset`, `calib_offset`, GRF fields, reset names, hsfreq tables). `struct rockchip_inno_csidphy` stores validated `phy_configure_opts_mipi_dphy` and chosen `hsfreq`. `rockchip_inno_csidphy_power_on()` performs the main analog/digital reset and lane enable sequence.
- Dependencies/integration: uses generic PHY MIPI configure flow, runtime PM, `pclk`, one or two reset lines, GRF via `rockchip,grf`, and a memory-mapped PHY register block.
- Risks/study notes: resets are acquired but not explicitly toggled in the visible code, so either hardware comes out ready or runtime PM/reset controller side effects are relied upon. Like the RX0 driver, `hsfreq == 0` is treated as failure, which may exclude valid lowest-range entries on some tables. Calibration is only enabled above 1500 Mbps and only on variants with `calib_offset`.

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-inno-dsidphy.c`
- Purpose: Innosilicon combo PHY driver supporting both MIPI D-PHY transmit mode and LVDS output mode, with a large amount of analog/digital timing and PLL programming.
- Important symbols/config: `struct inno_dsidphy` stores current `mode`, validated `dphy_cfg`, and an internal PLL model (`prediv`, `fbdiv`, `rate`). `inno_dsidphy_pll_calc_rate()` computes the best divider pair; `inno_dsidphy_mipi_mode_enable()` translates D-PHY timing options into register counters; `inno_dsidphy_lvds_mode_enable()` is a separate fixed-sequence path.
- Dependencies/integration: generic PHY with `.set_mode` and `.configure`, runtime PM, `ref` and `pclk` clocks, APB reset, and SoC-specific timing tables selected from the `of_match` data.
- Risks/study notes: the implementation is table- and formula-heavy, so unit mismatches matter. The `MAX_1_5GHZ` timing table entries appear to use small integer “MHz-like” rates while other tables use Hz, yet comparisons are against `pll.rate` in Hz; that inconsistency deserves scrutiny because it affects timing-row selection. `pclk_host` exists in the struct but is unused in the visible file.

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-inno-hdmi.c`
- Purpose: large HDMI 2.0 transmitter PHY driver for RK3228/RK3328 that combines PHY power sequencing, pre/post PLL programming, TMDS analog tuning tables, IRQ-based ESD recovery on RK3328, and a clock provider exposing the pixel clock.
- Important symbols/config: `struct inno_hdmi_phy` owns regmap/clocks/PHY/clock-provider state; `pre_pll_cfg_table[]`, `post_pll_cfg_table[]`, and per-SoC `phy_cfg` tables are the main hardware knowledge base. `inno_hdmi_phy_get_tmdsclk()` adjusts TMDS rate based on bus width. Per-SoC `clk_ops` implement PLL-backed clock behavior, while per-SoC `ops` handle power sequences.
- Dependencies/integration: depends on regmap MMIO, clocks (`sysclk`, `refpclk`, `refoclk`), nvmem `cpu-version` on RK3328, optional IRQ, generic PHY, and OF clock provider registration.
- Risks/study notes: correctness hinges on selecting exact table matches for `(pixclock, tmdsclock)`; unsupported combinations fail hard. The file mixes PHY and clock-provider roles, so consumer ordering matters. RK3328 IRQ handling force-cycles `PDATA_EN` after ESD-related interrupts, a hardware-specific recovery path worth remembering when debugging intermittent link drops.

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`
- Purpose: broad Rockchip USB2 PHY driver family for many SoCs, covering OTG/host ports, suspend/resume, 480 MHz clock export, charger detection, extcon signaling, per-port IRQs or muxed IRQs, and extensive per-SoC register maps.
- Important symbols/config: `struct rockchip_usb2phy_cfg` is the core SoC description, with `clkout_ctl`, per-port register field maps, optional tuning hook, and charger-detect wiring. `struct rockchip_usb2phy_port` carries OTG/host state machines and delayed works. `property_enable()`/`property_enabled()` abstract hiword-write GRF fields. Large config tables (`rk3036_phy_cfgs`, `rk3399_phy_cfgs`, `rk3588_phy_cfgs`, etc.) are effectively the driver’s hardware ABI.
- Dependencies/integration: uses generic PHY, extcon, power-supply charger types, reset, syscon regmaps, clocks, USB `dr_mode`, optional external extcon provider, and OF child nodes named `otg-port` / `host-port`. Also registers a `clk_usbphy_480m` clock provider.
- Risks/study notes: this file embeds multiple asynchronous state machines: OTG role handling, charger detection, and host disconnect polling. Behavior depends heavily on correct DT child layout and SoC config-table selection by `reg` value. Some ports intentionally avoid software suspend control (`phy_sus` fixed to controller-owned values), and newer SoCs add explicit disconnect IRQs, so debugging must start from the exact config table entry in use.
