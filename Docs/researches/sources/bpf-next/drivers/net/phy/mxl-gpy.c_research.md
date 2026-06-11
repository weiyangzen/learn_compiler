# Research: sources/bpf-next/drivers/net/phy/mxl-gpy.c

Source group: `group-002699-66196256ba9e`
Grouped report: `Docs/researches/groups/group-002699-66196256ba9e_research.md`

## `sources/bpf-next/drivers/net/phy/mxl-gpy.c`
- Purpose: MaxLinear GPY Clause 45 PHY driver family for GPY11x/21x/24x and MxL862x parts, covering link bring-up, interface switching, interrupts, WoL, hwmon temperature, LEDs, loopback, and PHY stats.
- Important symbols/config:
  - `struct gpy_priv` stores firmware version, mailbox lock, WoL state, RX error accumulator, and loopback cooldown timestamp.
  - `ver_need_sgmii_reaneg[]` gates an SGMII re-autoneg workaround by firmware version.
  - Register blocks are split across standard registers (`PHY_CTL1`, `PHY_MIISTAT`, `PHY_IMASK`) and vendor MMDs (`VSPEC1_*`, `VPSPEC2_*`).
- Dependencies:
  - Heavily uses phylib C45 helpers such as `genphy_c45_pma_read_abilities`, `genphy_c45_an_config_aneg`, `genphy_c45_check_and_restart_aneg`, `genphy_read_master_slave`.
  - Optional hwmon path depends on `CONFIG_HWMON`; temperature conversion differs for `MXL86252/MXL86282`.
- Integration role:
  - `gpy_probe()` initializes private state, reads firmware version, optionally disables IRQ support unless DT property `maxlinear,use-broken-interrupts` is present, and registers hwmon.
  - `gpy_config_aneg()` combines MDIX programming, C45 AN config, 1G advertisement setup, and firmware-specific SGMII restart workarounds.
  - `gpy_read_status()` derives speed/duplex from `PHY_MIISTAT`, switches SERDES mode between SGMII and 2500BASE-X, and refreshes MDIX/master-slave state.
  - `gpy_drivers[]` enumerates per-PHY variants, mostly reusing the same behavior with small `config_init`/loopback differences.
- Risks:
  - Interrupt handling contains a known stuck-low IRQ workaround using mailbox reads; timing-sensitive behavior is explicitly documented.
  - `gpy_update_mdix()` has an `else if` chain without braces; behavior is valid C but easy to misread during maintenance.
  - WoL writes MAC bytes via `phy_set_bits_mmd()`, so correctness depends on target registers being otherwise zero or compatible with OR-style programming.
- Study notes:
  - Read `gpy_config_aneg()`, `gpy_read_status()`, and `gpy_handle_interrupt()` together; they capture most device-specific behavior beyond generic phylib.
  - The LED API support is relatively complete: manual brightness, trigger mapping, and polarity control.
