## `sources/bpf-next/drivers/net/phy/dp83867.c`
- Purpose: Linux PHY driver for TI `DP83867`, covering probe/init, reset, status, interrupts, WoL, tunables, SGMII/RGMII mode setup, LED control, and in-band SGMII autoneg hooks.
- Important symbols/config: `struct dp83867_private` stores DT/NVMEM-derived state; `dp83867_of_init()` parses `ti,clk-output-sel`, `ti,rx/tx-internal-delay`, `ti,fifo-depth`, `rx-fifo-depth`, lane swap, `ti,dp83867-rxctrl-strap-quirk`, `ti,sgmii-ref-clock-output-enable`, and optional NVMEM `io_impedance_ctrl`. Key registers are `PHYCTRL`, `CFG2/3/4`, `RGMIICTL`, `RGMIIDCTL`, `IO_MUX_CFG`, `SGMIICTL`, WoL registers, and LEDCR1/2.
- Dependencies: heavy use of phylib helpers (`genphy_*`, `phy_modify[_mmd]`, `phy_set/clear_bits[_mmd]`), OF and NVMEM APIs, ethtool WoL/tunable/LED abstractions, and TI DT binding constants from `ti-dp83867.h`.
- Integration role: registered through `module_phy_driver()`. `probe` allocates private state, `config_init` applies strap workarounds and interface-specific programming, `link_change_notify` re-triggers SGMII AN on link changes, and driver callbacks expose WoL/downshift/LED/in-band features to generic networking layers.
- Risks: `dp83867_set_wol()` does not check `phy_read*()`/`phy_write*()` return values consistently, so MDIO failures can be silently ignored; `config_init()` sometimes writes MMD registers without checking return codes; behavior depends heavily on DT correctness and hardware strap state, especially for RGMII delay and RX_CTRL quirks.
- Study notes: notable hardware workarounds include restoring `FLD_THR_CFG`, disabling falsely-advertised EEE, clearing `10M_SGMII_RATE_ADAPT`, lengthening SGMII AN timer, and forcing a DSP FFE setting after reset.

## `sources/bpf-next/drivers/net/phy/dp83869.c`
- Purpose: PHY driver for TI `DP83869` and `DP83561-SP`, supporting multiple operating modes beyond copper PHY usage: RGMII copper, RGMII/SGMII bridge, 100M/1000M media convert, SGMII copper, and fiber modes.
- Important symbols/config: `struct dp83869_private` carries FIFO depths, internal delays, IO impedance, port mirroring, clock output selection, strap quirk, and selected op-mode. `dp83869_of_init()` parses `ti,op-mode`, `ti,clk-output-sel`, delay properties via `phy_get_internal_delay()`, lane swap, and FIFO depth properties.
- Dependencies: phylib core plus clause 37 helpers (`genphy_c37_*`) for `RGMII_1000_BASE`, OF parsing, DT binding constants from `ti-dp83869.h`, and ethtool WoL/downshift APIs.
- Integration role: `probe()` allocates private state, derives the mode, marks fiber ports with `phydev->port = PORT_FIBRE`, then immediately runs `config_init()`. `config_init()` forces downshift, configures op-mode sequencing per datasheet section 9.4.8, enables interrupt output, programs clock mux and RGMII delay state.
- Risks: probe does full hardware programming rather than only setup, so failures happen early and reinit paths matter; some writes in config paths are unchecked; behavior branches on `mode` and `interface`, so invalid DT combinations can brick bring-up. Fiber mode disables autoneg in 100BASE-FX explicitly.
- Study notes: `config_aneg()`/`read_status()` switch between generic and clause-37 logic based on `mode`; `configure_mode()` is the core dispatch point worth tracing first.

## `sources/bpf-next/drivers/net/phy/dp83tc811.c`
- Purpose: TI `DP83TC811` PHY driver for a 10/100-class automotive PHY with SGMII control, WoL, interrupt management, suspend/resume handling, and basic reset/config.
- Important symbols/config: WoL is driven through `MII_DP83811_WOL_CFG` and associated MAC/secure-on-password registers; SGMII mode uses `MII_DP83811_SGMII_CTRL` bits `DP83811_SGMII_EN` and `DP83811_SGMII_AUTO_NEG_EN`; three interrupt status registers split enables in low bits and latched status in high bits.
- Dependencies: phylib helpers, netdevice MAC-address helpers, ethtool WoL API. No OF parsing is visible here.
- Integration role: `config_init()` toggles SGMII enable by interface mode and clears WoL state; `config_aneg()` mirrors `phydev->autoneg` into SGMII control before calling `genphy_config_aneg()`. Interrupt callbacks use the PHY framework state machine.
- Risks: `set_wol()` mostly ignores MDIO write errors and `get_wol()` does not check read failures; `config_init()` has a formatting oddity around `if (err < 0)` but functionally returns on error; `suspend()` only calls `genphy_suspend()` when WoL is disabled, so power behavior depends on `WOL_EN`.
- Study notes: interrupt handling is slightly unusual: `handle_interrupt()` reads status registers and checks `(enabled_bits << 8)` against status, matching the register layout comment.

## `sources/bpf-next/drivers/net/phy/dp83td510.c`
- Purpose: TI `DP83TD510E` 10BASE-T1L PHY driver with advanced diagnostics: SQI/MSE reporting, packet/error counters, LED control, cable test via TDR or ALCD fallback, and clause-45 BASE-T1 status management.
- Important symbols/config: `struct dp83td510_priv` stores persistent stats and whether the current cable test uses ALCD. The file defines a large TDR register model (`TDR_CFG*`, `FAULT_*`, undocumented `0x30e`) and a static `dp83td510_mse_sqi_map[]` for converting MSE thresholds to SQI 0..7.
- Dependencies: clause-45 phylib (`genphy_c45_*`, `genphy_c45_baset1_*`), ethtool netlink cable-test/MSE APIs, LED triggers, and MDIO MMD vendor-2 register space.
- Integration role: driver registers as `PHY_POLL_CABLE_TEST`; `get_features()` hardcodes supported linkmodes because full MDIO discovery may fail without clocking; `cable_test_start()` picks ALCD when link is already up, otherwise reconfigures the PHY for TDR and later restores hardware with `phy_init_hw()`.
- Risks: several comments explicitly rely on assumptions or reverse-engineered behavior, especially SSTDR timing and undocumented registers; packet counters clear only on exact sequential reads, so future changes must preserve ordering; `read_status()` reads `PHY_STS` with `phy_read()` despite the file mostly using MMD vendor-2 registers, so that register mapping is worth verifying.
- Study notes: the diagnostic paths are the most ABI-relevant part. `get_mse_capability()` intentionally advertises only average MSE plus channel A/link semantics for single-pair media.

## `sources/bpf-next/drivers/net/phy/dp83tg720.c`
- Purpose: TI `DP83TG720S` 1000BASE-T1 PHY driver built around documented/undocumented workarounds for unreliable link detection and synchronized-reset deadlocks, plus cable test, SQI, stats, and adaptive polling.
- Important symbols/config: polling/reset timing constants (`POLL_*`, `RESET_DELAY_*`) drive recovery strategy; `struct dp83tg720_priv` tracks accumulated stats and the last link-down timestamp; TDR support uses `open_alliance_helpers.h` to interpret Open Alliance fault status.
- Dependencies: clause-45 BASE-T1 phylib, jiffies/time helpers, ethtool cable-test/stat APIs, and OA helper functions for TDR decode. No IRQ support is wired despite register definitions.
- Integration role: `config_init()` always issues a reset workaround, optionally programs RGMII delays, wakes managed-mode PHYs, and refreshes master/slave state. `read_status()` resets the PHY on every observed link loss, restores master/slave config, and relies on `get_next_update_time()` for adaptive polling cadence.
- Risks: aggressive reset-on-link-loss behavior is deliberate but high impact; repeated resets can mask underlying issues or interact badly with peers. Several TDR registers are undocumented and configured with magic values. Comments describe empirically chosen timing rather than datasheet-backed settings.
- Study notes: top-of-file commentary is part of the implementation contract here. The key logic is split across `dp83tg720_soft_reset()`, `dp83tg720_read_status()`, and `dp83tg720_get_next_update_time()`.

## `sources/bpf-next/drivers/net/phy/et1011c.c`
- Purpose: minimal driver for LSI `ET1011C` PHYs, mainly customizing autoneg reset behavior and reprogramming FIFO/interface settings when link speed changes to gigabit.
- Important symbols/config: `ET1011C_STATUS_REG`, `ET1011C_CONFIG_REG`, speed mask, FIFO depth bits, GMII interface bits, and `ET1011C_SYS_CLK_EN`. `et1011c_read_status()` uses a static `speed` cache to avoid reprogramming unless speed changed.
- Dependencies: generic phylib (`genphy_config_aneg`, `genphy_read_status`) and basic MDIO accessors.
- Integration role: exported as a simple `phy_driver` with only `.config_aneg` and `.read_status`; all other behavior falls back to generic PHY framework handling.
- Risks: file-scope `static int speed` is shared across all instances, so multiple PHY devices would interfere. Error handling in `read_status()` ignores failed secondary reads/writes. The code only reconfigures on gigabit transition and does nothing explicit for lower-speed rollback.
- Study notes: tiny driver; the non-obvious part is the global `speed` cache and the gigabit-specific write to `CONFIG_REG`.

## `sources/bpf-next/drivers/net/phy/fixed_phy.c`
- Purpose: emulated fixed-MDIO bus for pseudo PHYs whose link/speed/duplex are software-defined rather than backed by real MDIO hardware.
- Important symbols/config: `NUM_FP` limits the pool to 8 pseudo-PHYs; `struct fixed_phy` stores current `fixed_phy_status`, owning `phy_device`, and optional `link_update()` callback; `fixed_mdio_read()` synthesizes register values through `swphy_read_reg()`.
- Dependencies: phylib bus/device registration, OF node ownership, bitmap allocation helpers, and local `swphy.h` emulation helpers. Exported APIs: `fixed_phy_register`, `fixed_phy_unregister`, `fixed_phy_change_carrier`, `fixed_phy_set_link_update`.
- Integration role: module init registers a synthetic `mii_bus` named `"fixed-0"`. Consumers register fixed PHYs against it and then use normal phylib attachment flows; reads funnel through `swphy_read_reg()` based on the stored status.
- Risks: hard cap of 8 entries; global singleton bus/state means no namespace isolation. `fixed_phy_register()` forcibly sets `status.link = true`, overriding caller-provided link state. Writes are ignored entirely, which is fine for fixed links but important for debugging expectations.
- Study notes: this file is infrastructure, not vendor hardware support. The synthetic bus only becomes usable after `mdiobus_register()`, so callers may see `-EPROBE_DEFER`.

## `sources/bpf-next/drivers/net/phy/icplus.c`
- Purpose: multi-device PHY driver covering ICPlus `IP175C`, `IP1001`, `IP101A`, and `IP101G`, including switch-like IP175C setup, RGMII delays, APS power-save, MDIX control, optional interrupt-pin muxing, and IP101G error counters.
- Important symbols/config: `ip101a_g_phy_priv` stores RXER/INTR_32 pin selection and counter accumulators. `ip101a_g_probe()` parses firmware properties `icplus,select-rx-error` and `icplus,select-interrupt`. `ip101a_g_has_page_register()` distinguishes IP101A vs IP101G despite shared PHY ID.
- Dependencies: phylib paged register helpers, device property API, ethtool string/stat callbacks, and generic suspend/resume/reset helpers.
- Integration role: multiple `phy_driver` entries share common helpers. `IP175C` init performs a one-time global switch reset/config through raw `mdiobus_*` calls, then fakes fixed 100/full state on LAN ports. `IP101G` exposes custom ethtool stats via page-based counter reads.
- Risks: `ip175c_config_init()` uses a static `full_reset_performed`, so behavior is global across devices and boots only the first encountered instance. Several paths ignore returned values from helper calls after loops. The IP101A/IP101G type probe uses register side effects and assumes safe restore.
- Study notes: the IP101A/IP101G split is the most interesting part: same PHY ID, differentiated by whether page register behavior matches expectations.

## `sources/bpf-next/drivers/net/phy/intel-xway.c`
- Purpose: Intel/Lantiq XWAY PHY driver family with RGMII skew programming, interrupt handling, default LED programming, and flexible LED hw-control exposure through phylib LED APIs.
- Important symbols/config: `xway_internal_delay[]` maps index to picoseconds; `xway_gphy_rgmii_init()` interprets `phy-mode` plus `phy_get_internal_delay()` values and warns if plain `rgmii` is used while straps still add delay. LED configuration spans standard register `XWAY_MDIO_LED` and many vendor MMD LED registers.
- Dependencies: phylib, OF child lookup for optional `leds` node, linkmode/bitfield helpers, and LED trigger/polarity abstractions.
- Integration role: `config_init()` masks interrupts, applies default LED setup unless DT supplies a `leds` subnode, clears pending IRQs, then configures RGMII delays. Different PHY revisions mainly differ in IDs and whether the 1.4 erratum workaround `xway_gphy14_config_aneg()` is applied.
- Risks: many vendor MMD writes in `xway_gphy_init_leds()` are unchecked after the first one. LED get/set logic is permissive and may not round-trip exactly for all combinations. Delay behavior intentionally preserves legacy strapped-delay behavior for plain `rgmii`, which can surprise users.
- Study notes: LED support is substantial here; `supported_triggers`, `xway_gphy_led_hw_control_set/get()`, and `xway_gphy_led_polarity_set()` define the userspace-visible LED ABI.

## `sources/bpf-next/drivers/net/phy/linkmode.c`
- Purpose: small utility module implementing pause capability resolution and advertisement encoding for ethtool linkmode bitmaps.
- Important symbols/config: `linkmode_resolve_pause()` computes effective TX/RX pause from local and partner advertisements per 802.3 rules; `linkmode_set_pause()` maps desired `tx`/`rx` booleans to `Pause` and `Asym_Pause` advertisement bits.
- Dependencies: only `linux/linkmode.h`; exported via `EXPORT_SYMBOL_GPL` for reuse across phylib/networking code.
- Integration role: pure helper layer, no driver registration. Other PHY/MAC code can call these functions during autoneg resolution or ethtool pause configuration.
- Risks: none in control flow, but the comments explicitly document semantic ambiguity in representing desired tx/rx pause with only two advertisement bits; callers must understand that “requested” pause and “resolved” pause are not perfectly invertible.
- Study notes: this file is useful background for any driver that manipulates pause bits manually; the comment blocks are effectively the spec summary.

## `sources/bpf-next/drivers/net/phy/lxt.c`
- Purpose: Intel/Level One LXT PHY family driver for `LXT970`, `LXT971`, and `LXT973`, with interrupt support and an A2-specific status-read workaround.
- Important symbols/config: separate interrupt enable/status registers for 970 and 971; `lxt973a2_update_link()` works around odd-register read corruption by priming reads and retrying; `lxt973_probe()` switches the port into fixed 100/full fiber mode when `PCR_FIBER_SELECT` is set.
- Dependencies: generic phylib helpers plus direct MDIO accesses. No OF/property parsing.
- Integration role: multiple `phy_driver` entries share common patterns; `LXT973-A2` overrides `.read_status` to use the erratum-safe path, while generic `LXT973` relies on generic status handling plus custom probe/config_aneg.
- Risks: `lxt973_probe()` abuses `phydev->priv` as a boolean sentinel by storing the function pointer `lxt973_probe`; that is unconventional and fragile. `lxt973a2_read_status()` manually resolves speed/duplex/pause and has narrow retry logic.
- Study notes: the A2 erratum workaround is the main reason this file exists instead of using generic phylib behavior.

## `sources/bpf-next/drivers/net/phy/marvell-88q2xxx.c`
- Purpose: Marvell automotive BASE-T1 PHY driver for `88Q2110` and `88Q2220`, including vendor init sequences, custom link-status reading, SQI, cable test, interrupts, suspend/resume, hwmon temperature support, and LED control.
- Important symbols/config: many vendor MMD registers are defined, especially AN/PCS link status, interrupt control, temperature sensor, and TDR blocks. `struct mmd_val` plus static init-sequence arrays encode required vendor bring-up scripts for different revisions. `mv88q2xxx_priv` currently tracks DT-driven LED0 enable.
- Dependencies: clause-45 phylib, Marvell PHY ID macros, ethtool cable-test/SQI APIs, OF child-node parsing for LEDs, and optional HWMON integration. `mv88q2xxx_write_mmd_vals()` is the reusable sequence runner.
- Integration role: `probe()` allocates private state, scans the `leds` child node, and registers hwmon support. `config_init()` forces `phydev->pma_extable`, prepares IRQ polarity/drive, optionally reclaims LED0 from TX_DISABLE, and re-enables temperature sensing after resets. `config_aneg()` delegates to generic C45 autoneg then forces a soft reset.
- Risks: much of the behavior depends on opaque vendor initialization tables and undocumented register meanings; wrong sequence ordering would likely break link. Link reading is custom because standard PMA/PMD status is incomplete, so future generic phylib changes will not automatically apply. Cable test uses a fixed `msleep(500)` and can time out with `-ETIMEDOUT`.
- Study notes: revision handling for `88Q2220` is keyed off `phydev->c45_ids.device_ids[MDIO_MMD_PMAPMD]`; that is central if adding new silicon revisions.

## `sources/bpf-next/drivers/net/phy/marvell-88x2222.c`
- Purpose: driver for Marvell `88X2222` dual-port transceiver bridging host-side XAUI to line-side `10GBASE-R`, `1000BASE-X`, or `SGMII`, with support for SFP/phy_port-managed line interface switching.
- Important symbols/config: `struct mv2222_data` holds current `line_interface`, supported line modes, and SFP link state. Core control registers are vendor PCS config/reset, 1GBASE-X/SGMII BMCR/BMSR/advertisement, and a PHY-specific status register used for resolved speed/duplex.
- Dependencies: phylib clause-45 helpers, `phy_port`/SFP sideband integration, `linux/phy_port.h`, and Marvell PHY IDs. The attach path uses `phy_port_ops` callbacks `configure_mii`, `link_up`, and `link_down`.
- Integration role: `probe()` seeds a broad supported-linkmode mask; `attach_mii_port()` advertises supported line interfaces to an attached port; `mv2222_configure_serdes()` selects line mode and triggers reconfiguration; runtime status logic can swap between 10G and 1G/SGMII modes when autoneg times out.
- Risks: both `mv2222_read_status_10g()` and `_1g()` use function-static `timeout` counters shared across all instances and ports, which is unsafe for multi-device systems. Mode switching is stateful and can flip line type after only a few failed polls. `line_interface == PHY_INTERFACE_MODE_NA` means “SFP absent / not configured”, so many paths intentionally no-op.
- Study notes: this driver is less a simple PHY and more a managed media converter. The interplay among `mv2222_swap_line_type()`, `mv2222_config_aneg()`, and `phy_port` callbacks is the main control-flow to understand.
