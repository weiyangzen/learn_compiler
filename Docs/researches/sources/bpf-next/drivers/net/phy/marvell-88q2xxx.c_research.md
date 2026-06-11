# Research: sources/bpf-next/drivers/net/phy/marvell-88q2xxx.c

Source group: `group-002694-cbbe4ea8f37b`
Grouped report: `Docs/researches/groups/group-002694-cbbe4ea8f37b_research.md`

## `sources/bpf-next/drivers/net/phy/marvell-88q2xxx.c`
- Purpose: Marvell automotive BASE-T1 PHY driver for `88Q2110` and `88Q2220`, including vendor init sequences, custom link-status reading, SQI, cable test, interrupts, suspend/resume, hwmon temperature support, and LED control.
- Important symbols/config: many vendor MMD registers are defined, especially AN/PCS link status, interrupt control, temperature sensor, and TDR blocks. `struct mmd_val` plus static init-sequence arrays encode required vendor bring-up scripts for different revisions. `mv88q2xxx_priv` currently tracks DT-driven LED0 enable.
- Dependencies: clause-45 phylib, Marvell PHY ID macros, ethtool cable-test/SQI APIs, OF child-node parsing for LEDs, and optional HWMON integration. `mv88q2xxx_write_mmd_vals()` is the reusable sequence runner.
- Integration role: `probe()` allocates private state, scans the `leds` child node, and registers hwmon support. `config_init()` forces `phydev->pma_extable`, prepares IRQ polarity/drive, optionally reclaims LED0 from TX_DISABLE, and re-enables temperature sensing after resets. `config_aneg()` delegates to generic C45 autoneg then forces a soft reset.
- Risks: much of the behavior depends on opaque vendor initialization tables and undocumented register meanings; wrong sequence ordering would likely break link. Link reading is custom because standard PMA/PMD status is incomplete, so future generic phylib changes will not automatically apply. Cable test uses a fixed `msleep(500)` and can time out with `-ETIMEDOUT`.
- Study notes: revision handling for `88Q2220` is keyed off `phydev->c45_ids.device_ids[MDIO_MMD_PMAPMD]`; that is central if adding new silicon revisions.
