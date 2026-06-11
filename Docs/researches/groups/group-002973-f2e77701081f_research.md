## `sources/bpf-next/drivers/phy/amlogic/phy-meson-axg-mipi-dphy.c`
- Purpose: digital/control-side MIPI D-PHY driver for AXG; it wraps an `"analog"` child PHY and programs the controller timing/state registers exposed by this block.
- Important symbols: `phy_meson_axg_mipi_dphy_priv` stores `regmap`, `clk`, `reset`, child `analog` PHY, and cached `phy_configure_opts_mipi_dphy`; `phy_meson_axg_mipi_dphy_power_on()` computes lane byte clock period and writes `MIPI_DSI_*` timing registers from validated MIPI D-PHY config.
- Dependencies: Linux generic PHY API, regmap MMIO, `clk`, reset controller, and another PHY obtained as `"analog"`. Device tree match is `"amlogic,axg-mipi-dphy"`.
- Integration role: sits above the analog PHY; `configure()` validates and forwards opts to the child analog PHY, then `power_on()` programs controller timing and lane power state based on `config.lanes`.
- Risks: `memcpy(&priv->config, opts, sizeof(priv->config))` copies from the union base rather than `&opts->mipi_dphy`; likely works because the member is first, but it is structurally brittle. Timing math depends on `hs_clk_rate` being sane; no explicit zero check beyond validator. Magic constants for watchdog/ULPS/analog timings are unexplained.
- Study notes: power sequencing is `phy_power_on(analog)` first, then enable local clocks/divider/reset pulse, then write timing registers, then lane power mask and ESC clock sync trigger.

## `sources/bpf-next/drivers/phy/amlogic/phy-meson-axg-mipi-pcie-analog.c`
- Purpose: shared AXG analog PHY block used by MIPI DSI and PCIe; this file only implements the DSI-facing analog programming path.
- Important symbols: `phy_axg_mipi_pcie_analog_priv` tracks `dsi_configured`, `dsi_enabled`, `powered`, plus cached MIPI config. `phy_dsi_analog_enable()` writes HHI syscon registers and derives `HHI_MIPI_CNTL2_CH_EN` from the requested lane count.
- Dependencies: syscon parent regmap (`syscon_node_to_regmap(parent_np)`), generic PHY API, MIPI D-PHY config validator. DT compatible is `"amlogic,axg-mipi-pcie-analog-phy"`.
- Integration role: exported as a child `"analog"` PHY for higher-level AXG MIPI/PCIe drivers. It can be configured before or after power-on; reconfiguration while powered triggers disable-delay-enable.
- Risks: PCIe side is not implemented here despite the block name. Lane-default case writes `reg = 0`, so invalid lane counts silently disable all channels after validation assumptions. Uses several undocumented magic register values.
- Study notes: bandgap and full analog enable are separated; `power_on()` always enables bandgap, and only enables DSI analog if `configure()` ran earlier.

## `sources/bpf-next/drivers/phy/amlogic/phy-meson-axg-pcie.c`
- Purpose: AXG PCIe PHY controller driver that wraps the shared `"analog"` PHY and a tiny local control register block.
- Important symbols: `MESON_PCIE_REG0` fields encode common clock, port selection, PHY clock, and powerdown; `MESON_PCIE_PHY_INIT` forces “two x1” plus common refclk. `phy_axg_pcie_reset()` resets both child analog PHY and external reset lines with 500 us delays.
- Dependencies: regmap MMIO, reset controller array, child `"analog"` PHY, generic PHY API. DT compatible is `"amlogic,axg-pcie-phy"`.
- Integration role: higher-level PCIe host code talks to this PHY; this driver initializes local mode bits, delegates analog init/power/reset to the child, and controls powerdown bit.
- Risks: hardcoded `MESON_PCIE_TWO_X1`/common-refclk configuration may only fit one topology. Very little validation around reset topology. No separate clock resource here, so correctness depends on surrounding hardware/boot state.
- Study notes: init path is simple: `phy_init(analog)`, write `MESON_PCIE_PHY_INIT`, reset external lines; power toggles only `MESON_PCIE_POWERDOWN`.

## `sources/bpf-next/drivers/phy/amlogic/phy-meson-g12a-mipi-dphy-analog.c`
- Purpose: G12A-specific analog MIPI D-PHY driver; unlike AXG, it directly programs HHI analog registers and exposes only analog functionality.
- Important symbols: `phy_g12a_mipi_dphy_analog_power_on()` writes fixed analog tuning values into `HHI_MIPI_CNTL0..2`, then enables clock/data lanes according to `config.lanes`.
- Dependencies: syscon parent regmap, generic PHY API, MIPI D-PHY config validator. DT compatible is `"amlogic,g12a-mipi-dphy-analog"`.
- Integration role: intended as the analog child PHY for a separate controller-side MIPI D-PHY driver.
- Risks: all analog coefficients are magic constants with no comments. Invalid/default lane cases degrade to `reg = 0`; correctness depends on validator rejecting bad lane counts. No explicit power-state tracking.
- Study notes: much smaller than AXG analog driver: configure only caches validated options, power-on emits one fixed recipe plus lane mask, power-off zeros all three HHI registers.

## `sources/bpf-next/drivers/phy/amlogic/phy-meson-g12a-usb2.c`
- Purpose: USB2 PHY driver for G12A/A1, programming a large internal register file including MPLL and per-SoC analog tuning.
- Important symbols: `phy_meson_g12a_usb2_init()` performs clock enable, reset, MPLL setup (`PHY_CTRL_R16..R18`), per-SoC analog tuning (`PHY_CTRL_R4`, `R13`, `R21`), and disconnect threshold programming. `meson_soc_id` selects G12A vs A1 behavior.
- Dependencies: MMIO regmap, `"xtal"` clock, `"phy"` reset, generic PHY API. `of_device_get_match_data()` supplies SoC ID from compatibles `"amlogic,g12a-usb2-phy"` and `"amlogic,a1-usb2-phy"`.
- Integration role: standalone UTMI PHY provider with bus width fixed to 8; consumers rely on init/exit only, with mode handled over UTMI rather than `set_mode`.
- Risks: long sequence of magic tuning values; lock status bits exist in register definitions but are not polled. Probe deasserts reset before creating the PHY, then init resets again. Behavior differences are only partially abstracted by `soc_id`.
- Study notes: this is a bring-up recipe rather than a dynamic controller; read the `init()` body as the spec.

## `sources/bpf-next/drivers/phy/amlogic/phy-meson-g12a-usb3-pcie.c`
- Purpose: combo PHY driver for G12A USB3/PCIe with one provider selecting mode through an OF phandle argument.
- Important symbols: two regmaps exist: normal MMIO `regmap` and synthetic CR-bus `regmap_cr` backed by `phy_g12a_usb3_pcie_cr_bus_{read,write}`. `phy_g12a_usb3_init()` performs USB3-specific workaround/tuning on CR-bus registers; PCIe mode mainly toggles `PHY_R0_PCIE_POWER_STATE` and reset.
- Dependencies: ref clock `"ref_clk"`, reset control array, generic PHY API, `dt-bindings/phy/phy.h` for `PHY_TYPE_USB3` and `PHY_TYPE_PCIE`.
- Integration role: OF translator `phy_g12a_usb3_pcie_xlate()` stores selected mode in `priv->mode` and returns the single PHY object, so later ops branch on the last requested mode.
- Risks: single shared `priv->mode` means concurrent USB3 and PCIe consumers are not supported. USB4/other modes are absent. CR-bus transactions rely on polling ACK with tight timeouts and no recovery beyond errors.
- Study notes: the CR-bus regmap abstraction is the main design trick; it lets later tuning use normal regmap helpers for the serialized register protocol.

## `sources/bpf-next/drivers/phy/amlogic/phy-meson-gxl-usb2.c`
- Purpose: USB2 PHY driver for GXL/GXM that manages reset, optional clock, host/device pulldown configuration, and simple power/reset sequencing.
- Important symbols: `phy_meson_gxl_usb2_set_mode()` directly toggles `DM_PULLDOWN`, `DP_PULLDOWN`, and `ID_PULLUP` in `U2P_R0`; `phy_meson_gxl_usb2_power_on()` clears `POWER_ON_RESET` then reapplies the cached mode.
- Dependencies: regmap MMIO, optional `"phy"` clock, optional shared `"phy"` reset, generic PHY API. Compatible is `"amlogic,meson-gxl-usb2-phy"`.
- Integration role: standalone USB2 PHY; starts in host mode at probe and exposes `set_mode`, `reset`, power, init/exit hooks.
- Risks: `mode` defaults to host and is reused on power-on even if consumer never called `set_mode`. No validation of clock presence beyond optional API. Power/reset logic depends on `is_enabled` rather than hardware readback.
- Study notes: compared with G12A, this is a lightweight pad-control driver; the important behavior is how USB host vs device maps to pull-up/pull-down bits.

## `sources/bpf-next/drivers/phy/amlogic/phy-meson8-hdmi-tx.c`
- Purpose: HDMI TX PHY driver for Meson8-family SoCs using HHI syscon writes and vendor-derived magic values.
- Important symbols: `phy_meson8_hdmi_tx_power_on()` chooses `hdmi_ctl0` based on TMDS clock threshold `2970 MHz`, writes `HHI_HDMI_PHY_CNTL0`, then pulses `HHI_HDMI_PHY_CNTL1` reset three times with delays. `power_off()` writes another fixed control word.
- Dependencies: parent syscon regmap, TMDS clock, generic PHY API. Compatible is `"amlogic,meson8-hdmi-tx-phy"`.
- Integration role: HDMI encoder/display pipeline consumer uses this PHY to power the analog transmitter around mode sets.
- Risks: almost entirely magic-value driven; comments explicitly state missing documentation. Probe fetches but does not otherwise use the MMIO resource except as a presence check.
- Study notes: this file is mainly about sequencing and clock-rate split, not about reusable field-level register programming.

## `sources/bpf-next/drivers/phy/amlogic/phy-meson8b-usb2.c`
- Purpose: USB2 PHY driver for Meson8/Meson8b/Meson8m2/GXBB with dual clocks, optional reset, and host-specific ACA/IDDQ handling.
- Important symbols: `phy_meson8b_usb2_match_data` toggles whether host mode should enable ACA detection. `phy_meson8b_usb2_power_on()` resets, enables `usb_general` and `usb`, sets clock/ref selections, pulses `POWER_ON_RESET`, and in host mode may enable ACA then validate `REG_ADP_BC_ACA_PIN_FLOAT`.
- Dependencies: regmap MMIO, clocks `"usb_general"` and `"usb"`, optional shared reset, USB DR mode from `of_usb_get_dr_mode_by_phy()`, generic PHY API.
- Integration role: standalone USB2 PHY whose behavior depends heavily on DT-provided controller role; it refuses probe if dual-role mode is unknown.
- Risks: failure path after ACA check powers clocks down and rearms reset, but mode assumptions remain cached. Large amount of bit definitions are unused here; only a subset is actively controlled. Device mode does not perform much explicit setup beyond shared bring-up.
- Study notes: match data matters more than compatible name alone; Meson8 lacks host ACA enable, later families enable it and validate ID detect.

## `sources/bpf-next/drivers/phy/apple/Kconfig`
- Purpose: introduces `CONFIG_PHY_APPLE_ATC` for the Apple Type-C PHY driver.
- Important configuration: tristate, depends on Apple ARM64 or `COMPILE_TEST` without `GENERIC_ATOMIC64`, depends on `TYPEC`, selects `GENERIC_PHY` and `APPLE_TUNABLE`.
- Integration role: gates compilation of the Apple ATC PHY implementation and its tunable-firmware dependency.
- Risks: the non-Apple `COMPILE_TEST` path still excludes `GENERIC_ATOMIC64`, so some build environments will not cover it.
- Study notes: help text states the PHY spans USB2/USB3/USB4/Thunderbolt/DP, matching the very broad scope of `atc.c`.

## `sources/bpf-next/drivers/phy/apple/Makefile`
- Purpose: build glue for the Apple PHY directory.
- Important configuration: `obj-$(CONFIG_PHY_APPLE_ATC) += phy-apple-atc.o` and `phy-apple-atc-y := atc.o`.
- Integration role: single-object module composition; no per-feature subobjects yet.
- Risks: none visible; build shape is intentionally minimal.
- Study notes: useful when mapping Kconfig symbol to resulting module name (`phy-apple-atc`).

## `sources/bpf-next/drivers/phy/apple/atc.c`
- Purpose: large reverse-engineered Apple Type-C combo PHY driver handling USB2, USB3, USB4/TBT, DisplayPort, a DWC3 reset controller, and Type-C switch/mux integration.
- Important symbols: `struct apple_atcphy` is the core state container with five MMIO regions, parsed firmware tunables, three PHY instances (`usb2`, `usb3`, `dp`), Type-C switch/mux objects, reset controller, mode/orientation state, and a mutex. `atcphy_modes[]` is the central policy table mapping logical modes to crossbar/lane/pipehandler behavior.
- Dependencies: generic PHY API, Type-C switch/mux/altmode APIs, DP/USB PD headers, Apple tunables (`APPLE_TUNABLE`), reset-controller framework, direct MMIO polling helpers. Compatible is `"apple,t8103-atcphy"`.
- Integration role: this is both a PHY provider and a coordination hub. Type-C orientation updates `swap_lanes`; mux state selects `APPLE_ATCPHY_MODE_*`; USB3 set_mode configures the internal pipe mux; DP `configure()` programs link-rate-specific PLL/lane settings; reset-controller hooks expose DWC3 reset through the PHY block.
- Risks: much of the register interface is undocumented and reverse engineered; many names are `UNK*`, large magic sequences exist, and USB4 pipehandler support explicitly falls back to USB2-only dummy mode. The provider returns shared PHY objects, so correctness depends on serialized external use and the internal mutex. Tuning data is mandatory for SS/DP/TBT paths; comments say USB2-only works without it.
- Study notes: key reading order is `atcphy_modes[]`, `atcphy_apply_tunables()`, pipehandler configuration, `atcphy_configure()`, then the USB3/DP-specific PHY ops. The file’s architecture is policy-table driven rather than separate drivers per protocol.

## `sources/bpf-next/drivers/phy/broadcom/Kconfig`
- Purpose: Broadcom PHY driver menu and symbol definitions for multiple USB/PCIe/SATA families.
- Important configuration: each symbol maps a platform family to `GENERIC_PHY`; some also select `EXTCON`, `MFD_SYSCON`, `PHYLIB`, or `SOC_BRCMSTB`. Defaults are enabled for certain Broadcom arch configs.
- Integration role: top-level build/visibility control for all Broadcom PHY sources in this subset.
- Risks: several symbols have complex dependency expressions, especially MDIO/PHYLIB-based PCIe/USB3 drivers; compile coverage can differ a lot from runtime coverage.
- Study notes: useful map from source file to Kconfig symbol, especially `PHY_BCM_SR_USB`, `PHY_BCM_SR_PCIE`, `PHY_NS2_PCIE`, `PHY_NS2_USB_DRD`, and `PHY_BRCM_SATA`.

## `sources/bpf-next/drivers/phy/broadcom/Makefile`
- Purpose: build wiring for Broadcom PHY drivers.
- Important configuration: one-to-one object mapping for most drivers; `phy-brcm-usb-dvr.o` is a multi-object composite built from `phy-brcm-usb.o`, `phy-brcm-usb-init.o`, and `phy-brcm-usb-init-synopsys.o`.
- Integration role: clarifies which Kconfig symbols produce standalone objects versus composite modules.
- Risks: none in-file; but composite USB driver means behavior may be split across helper files not all shown here.
- Study notes: `phy-brcm-usb-init-synopsys.c` is not standalone; it plugs into the broader `phy-brcm-usb-dvr` module.

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-cygnus-pcie.c`
- Purpose: Cygnus PCIe PHY driver managing up to two PHY child nodes by toggling per-PHY IDDQ bits in one shared config register.
- Important symbols: `cygnus_pcie_phy_core` owns MMIO base and mutex; `cygnus_pcie_power_config()` clears/sets `PCIE{0,1}_PHY_IDDQ_SHIFT` bits and delays 50 ms on enable.
- Dependencies: generic PHY API, child DT nodes with `reg` IDs, simple MMIO. Compatible is `"brcm,cygnus-pcie-phy"`.
- Integration role: exposes multiple PHYs from one platform device; each child node gets its own `struct phy`, but all funnel through the shared register and mutex.
- Risks: only IDs 0 and 1 are valid; malformed child nodes fail probe. There is no explicit reset or reference-clock handling here, so larger PCIe bring-up lives elsewhere.
- Study notes: child-node enumeration is the interesting part; this driver is closer to a small multiplexer than a full PHY calibration block.

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-kona-usb2.c`
- Purpose: minimal Kona USB2 PHY driver performing OTG power sequencing and a short soft-reset dance.
- Important symbols: `bcm_kona_usb_phy_power()` manipulates `OTGCTL` reset/power bits; `bcm_kona_usb_phy_init()` toggles `P1CTL_SOFT_RESET` with a 2 ms hold.
- Dependencies: simple MMIO and generic PHY API; compatible is `"brcm,kona-usb2-phy"`.
- Integration role: standalone UTMI PHY with bus width fixed to 8 bits.
- Risks: no clocks, regulators, or reset controls are modeled, so platform integration must already supply a usable register block/clocking. No mode switching support.
- Study notes: this file is intentionally tiny; the only substantive state machine is in the reset ordering around `OTGCTL` and `P1CTL`.

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-ns-usb2.c`
- Purpose: Northstar USB2 PHY init driver that recalculates PLL NDIV from the actual reference clock and writes it via BCMA/DMU USB2 control.
- Important symbols: `bcm_ns_usb2_phy_init()` enables `ref_clk`, reads `BCMA_DMU_CRU_USB2_CONTROL` fields, derives `usb_pll_ndiv` for a 1.92 GHz target, unlocks DMU PLL settings via syscon magic `0x0000ea68`, writes NDIV, then relocks.
- Dependencies: BCMA register definitions, syscon regmap phandle `"brcm,syscon-clkset"`, `"phy-ref-clk"` clock, generic PHY API.
- Integration role: one-shot initialization provider for USB2 controller consumers.
- Risks: only `.init` is implemented; clock is enabled only temporarily during programming. Reference clock rate of zero is treated as fatal. Magic unlock value is undocumented in-file.
- Study notes: this is more clock-programming glue than a runtime PHY controller.

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-ns-usb3.c`
- Purpose: Northstar USB3 PHY init via MDIO transactions, with separate sequences for AX and BX families.
- Important symbols: `bcm_ns_usb3_phy_init_ns_{ax,bx}()` program PHY internal blocks (`PLL30`, `PIPE`, `TX_PMD`) by first selecting a block page through `BCM_NS_USB3_PHY_BASE_ADDR_REG`. BX does a fuller PLL/PLL monitor/LFPS recipe; AX is shorter.
- Dependencies: MDIO device transport, BCMA reset register for the USB3 system soft reset, family selection from OF match data.
- Integration role: the PHY itself is created from the MDIO device probe, not a platform device; consumers use generic PHY, while MDIO carries the low-level access path.
- Risks: most `bcm_ns_usb3_mdio_phy_write()` calls ignore return values after the first block-select, so partial failures can go unnoticed. Family mismatch hits `WARN_ON(1)` and returns `-ENOTSUPP`.
- Study notes: the unusual part is that the USB3 PHY is surfaced as an MDIO-driven PHY provider instead of using direct MMIO access.

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-ns2-pcie.c`
- Purpose: Northstar2 PCIe PHY init over MDIO, limited to setting the 100 MHz reference clock amplitude.
- Important symbols: `ns2_pci_phy_init()` selects `PLL_AFE1_100MHZ_BLK` page and writes `PLL_CLK_AMP_2P05V`.
- Dependencies: MDIO device, generic PHY API, compatible `"brcm,ns2-pcie-phy"`.
- Integration role: lightweight MDIO-backed PHY provider for PCIe consumers.
- Risks: very narrow functionality; if more setup is needed on some boards, it is not modeled here. Only two MDIO writes are performed, with plain error propagation.
- Study notes: useful mainly as a contrast with more complex Broadcom PHYs; this one is effectively a single calibration knob.

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-ns2-usbdrd.c`
- Purpose: Northstar2 USB2 DRD PHY driver with extcon/GPIO-based cable-role detection and dynamic host/device mode switching.
- Important symbols: `ns2_phy_driver` combines several MMIO regions, GPIOs for `id`/`vbus`, IRQs, extcon, and delayed work. `extcon_work()` samples GPIO state and drives both extcon state and PHY mode transitions through `connect_change()`.
- Dependencies: generic PHY API, extcon, GPIO descriptors/IRQs, multiple named MMIO resources (`icfg`, `rst-ctrl`, `crmu-ctrl`, `usb2-strap`), polling helper for PLL lock.
- Integration role: both a PHY provider and cable-role detector. `power_on()` configures distinct host/device sequences, including PLL reset/lock, strap writes, and overcurrent polarity setup.
- Risks: state machine is implicit in GPIO combinations and delayed work; there is no explicit locking around `new_state` or register updates. Uses global `system_power_efficient_wq`. Disconnect path updates extcon but does not power down immediately.
- Study notes: the separation is `init()` sets FSM mode bits, `power_on()` performs the heavy mode-specific bring-up, and IRQ-driven work chooses `EVT_HOST` vs `EVT_DEVICE`.

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-sr-pcie.c`
- Purpose: Stingray PCIe PHY provider for up to nine PHYs, where availability depends on a hardware PIPEMUX strap and one special PAXC PHY has separate power checks.
- Important symbols: `pipemux_table[]` maps strap value to a bitmap of RC-capable cores. `pcie_core_is_for_rc()` decides whether a given PHY should initialize successfully. `sr_paxc_phy_init()` checks MHB power-good bits for the ninth PHY.
- Dependencies: base MMIO plus syscon phandles `"brcm,sr-cdru"` and `"brcm,sr-mhb"`, generic PHY API. Xlate uses phandle arg index to choose one of nine PHYs.
- Integration role: acts as a policy gate for PCIe core bring-up; consumers get a PHY object, but `init()` may fail with `-ENODEV` if the hardware strap assigned that core to endpoint mode or disabled it.
- Risks: correct operation depends entirely on accurate `pipemux_table[]` encoding. Invalid strap values abort probe. No dynamic reconfiguration of PIPEMUX is attempted.
- Study notes: this is a topology-discovery driver more than a traditional PHY programming driver.

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-sr-usb.c`
- Purpose: Stingray USB PHY driver supporting either a combo HS+SS block or an HS-only block via different offset tables.
- Important symbols: `bcm_usb_phy_cfg` carries type/version/offset table. `bcm_usb_ss_phy_init()` programs suspend, seq-start, resetb, then polls lock; `bcm_usb_hs_phy_init()` toggles U2 PLL resetb and polls lock. `bcm_usb_phy_xlate()` returns either indexed combo PHYs or the single HS PHY.
- Dependencies: generic PHY API, MMIO, OF match data for `"brcm,sr-usb-combo-phy"` and `"brcm,sr-usb-hs-phy"`.
- Integration role: one platform device can publish two PHYs in combo mode: index 0 HS, index 1 SS. Reset support only does something meaningful for HS via `CORERDY`.
- Risks: register layouts are hardcoded by version and not runtime-validated. Combo provider stores an array in drvdata, so callers must pass valid phandle args. No power-off/clock management hooks are exposed.
- Study notes: offset-table abstraction is the core pattern here; the actual init logic is short once offsets and bit positions are selected.

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm63xx-usbh.c`
- Purpose: variant-heavy USB host/device PHY controller for BCM63xx, normalizing different register maps and power/setup quirks under one generic PHY.
- Important symbols: `bcm63xx_usbh_phy_variant` defines per-SoC register offsets plus which bits to set/clear for power, setup, swap control, test port, and device mode. `bcm63xx_usbh_phy_xlate()` stores `device_mode` from the phandle argument before using simple xlate.
- Dependencies: optional clocks `"usbh"`/`"usb_ref"`, exclusive reset, generic PHY API, multiple compatible-specific variant tables.
- Integration role: consumer selects host/device via phandle arg; init enables clocks, resets, configures endian swap, setup bits, USB sim/test-port values, and optional device-mode UTMI bits; power_on/off only manipulate PLL control bits when present.
- Risks: several macros around `USBH_PLLC_CLKSEL_MASK` look suspiciously defined from the mask instead of the shift, but that field is not used in visible code. Many SoC behaviors are magic or inferred from vendor BSP values. `device_mode` is mutable global state on the provider.
- Study notes: this file is best read as a compatibility table plus a generic init engine; per-SoC differences live almost entirely in `variant`.

## `sources/bpf-next/drivers/phy/broadcom/phy-brcm-sata.c`
- Purpose: Broadcom SATA PHY driver spanning many STB/iProc/DSL generations, with per-port PHY instances and per-family bring-up/calibration sequences.
- Important symbols: `brcm_sata_port` stores per-port DT-controlled knobs: `ssc_en`, `rxaeq_mode`, manual `rxaeq_val`, and `tx_amplitude_val`. `brcm_sata_phy_wr()`/`rd()` abstract banked PCB register access, including different per-port spacing rules. `brcm_sata_phy_init()` dispatches to family-specific init helpers.
- Dependencies: generic PHY API, child DT nodes with `reg`, and optionally named MMIO resource `"phy-ctrl"` for NS2. Compatible data selects `enum brcm_sata_phy_version`.
- Integration role: each child node becomes a PHY. Some families support post-init `calibrate()` (`STB_28NM`/`40NM`). DT properties influence SSC and RX equalization behavior before init runs.
- Risks: heavy use of undocumented magic constants and polling for PLL lock. Invalid/manual RXAEQ settings can return `-EINVAL`. Register banking behavior differs by family, so wrong compatible/resource mapping would silently program the wrong addresses.
- Study notes: useful structure is shared helpers first, then family recipes: STB SSC/RXAEQ tuning, 16nm-specific tuning, NS2/NSP/SR OOB+PLL recipes, DSL sequence. DT property handling near probe shows the externally tunable inputs.

## `sources/bpf-next/drivers/phy/broadcom/phy-brcm-usb-init-synopsys.c`
- Purpose: helper module for newer Broadcom Synopsys-based USB controller/PHY blocks, supplying family-specific init/uninit ops used by a larger USB PHY driver.
- Important symbols: `brcm_usb_init_params` is not defined here but is the integration contract; this file fills `params->ops` in `brcm_usb_dvr_init_{74110,7216,7211b0}()`. Key helpers are `usb_init_common_{7211b0,7216,74110}()`, `usb_uninit_common_*()`, `usb_init_xhci()`, and 7211b0-specific MDIO/USB2 eye-fix routines.
- Dependencies: Broadcom STB USB helper macros from `"phy-brcm-usb-init.h"`, optional syscon regmap for PIARBCTL, multiple MMIO regions supplied through `params->regs`.
- Integration role: not a standalone driver; it packages family-specific power, wake, clock-switch, PHY/BDC/XHCI reset, dual-role selection, and analog tuning logic for the parent Broadcom STB USB driver.
- Risks: much behavior depends on external `params` fields and helper macros not shown here. Several paths branch on `wake_enabled`, `supported_port_modes`, and presence of optional register blocks; misuse by the parent could leave hardware half-configured. 7211b0 MDIO access spins on busy bits without timeout helpers.
- Study notes: the main value is in the ops tables at the bottom. To understand runtime flow, map which parent calls `init_ipp`, `init_common`, `init_xhci`, `uninit_common`, `uninit_xhci`, and dual-role accessors.
