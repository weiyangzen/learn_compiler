# Research: sources/bpf-next/drivers/net/phy/microchip_t1.c

Source group: `group-002697-22c5d80705b2`
Grouped report: `Docs/researches/groups/group-002697-22c5d80705b2_research.md`

## `sources/bpf-next/drivers/net/phy/microchip_t1.c`
- Purpose: PHY driver for Microchip LAN87xx/LAN937x/LAN887x T1 parts, covering init sequences, interface mode setup, forced master/slave handling, interrupts, SQI, cable diagnostics, stats, and LAN887x PTP integration.
- Important symbols: `access_ereg()` and `access_ereg_modify_changed()` abstract vendor “external register” banks; large `access_ereg_val`/`lan887x_regwr_map` tables encode silicon bring-up sequences; `lan887x_priv` stores cumulative stats and the optional `mchp_rds_ptp_clock`.
- Dependencies: uses generic phylib helpers (`genphy_*`, `phy_*_mmd`, `phy_read_poll_timeout`, ethtool cable-test helpers) and the Microchip RDS PTP layer via `mchp_rds_ptp_probe()`, `mchp_rds_ptp_top_config_intr()`, and `mchp_rds_ptp_handle_interrupt()`.
- Integration role: registers three `struct phy_driver` instances. LAN87xx/LAN937x use Clause 22 plus vendor bank access; LAN887x is Clause 45-heavy, exposes stats, supports RGMII/SGMII SKU gating, and conditionally enables PTP when interrupts are available.
- Risks: `lan87xx_cable_test_report()` uses `pos_peak_in_phases_hybrid` in decision logic but never assigns it, making the fault-detection checks suspect; many init/cable-test flows are raw magic-value scripts from app notes, so maintenance depends on exact silicon revisions; in `lan887x_phy_init()` the pin-mux enable `phy_modify_mmd()` return value is ignored.
- Study notes: LAN887x speed changes are intentionally disruptive and require both chip and PHY soft resets; cable diagnostics hard-reset the PHY in and out of test mode, then rebuild normal configuration.
