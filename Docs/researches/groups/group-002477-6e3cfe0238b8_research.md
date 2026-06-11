## `sources/bpf-next/drivers/net/ethernet/intel/e1000/e1000_hw.c`
Purpose: shared low-level hardware support for legacy Intel `e1000` MAC/PHY devices. This file owns MAC/PHY/EERPOM bring-up, media detection, reset/init, copper vs fiber/serdes link setup, MDIO/EEPROM transactions, LED control, statistics clearing, and a set of silicon/PHY-specific workarounds.

Important symbols/configuration:
- Device/PHY classification: `e1000_set_mac_type()`, `e1000_set_media_type()`, `e1000_set_phy_type()`, `e1000_detect_gig_phy()`.
- Init/reset path: `e1000_reset_hw()`, `e1000_init_hw()`, `e1000_setup_link()`, `e1000_setup_copper_link()`, `e1000_setup_fiber_serdes_link()`.
- PHY configuration variants:
  - IGP: `e1000_phy_init_script()`, `e1000_copper_link_igp_setup()`, DSP/FFE tuning in `e1000_config_dsp_after_link_change()`.
  - Marvell M88: `e1000_copper_link_mgp_setup()`, `e1000_set_vco_speed()`, `e1000_polarity_reversal_workaround()`.
  - RTL/CE4100 path: `gbe_dhg_phy_setup()`, CE4100-specific MDIO/flash register access in `e1000_read_phy_reg_ex()` / `e1000_write_phy_reg_ex()` / EEPROM helpers.
- Flow control/autoneg: `e1000_phy_setup_autoneg()`, `e1000_config_fc_after_link_up()`, `e1000_force_mac_fc()`. `hw->fc`, `hw->original_fc`, `hw->autoneg`, `hw->autoneg_advertised` drive most behavior.
- EEPROM/MDIO transport layers:
  - PHY: `e1000_read_phy_reg()` / `e1000_write_phy_reg()` with paged-register support for IGP PHYs and `e1000_phy_lock`.
  - EEPROM: `e1000_init_eeprom_params()`, `e1000_read_eeprom()`, `e1000_write_eeprom()`, bit-banged SPI/Microwire helpers and `e1000_eeprom_lock`.
- Tables/locking: `e1000_igp_cable_length_table[]`, `dsp_reg_array[]`, global `DEFINE_MUTEX(e1000_eeprom_lock)`, `DEFINE_SPINLOCK(e1000_phy_lock)`.

Dependencies:
- Heavy reliance on `e1000.h` for register macros, device/PHY IDs, struct fields, error codes, and MMIO helpers like `er32`, `ew32`, `E1000_WRITE_FLUSH`.
- Linux kernel timing/scheduling primitives: `msleep`, `udelay`, `cond_resched`.
- Kernel bitfield extraction via `FIELD_GET`.
- CE4100 path uses raw `readl`/`writel` and flash macros (`GBE_CONFIG_FLASH_READ/WRITE`).

Integration role:
- This is the hardware-abstraction core that higher driver layers call to identify silicon, initialize hardware state, negotiate link, read permanent MAC address, and manage persistent settings in EEPROM.
- It encapsulates many per-generation quirks so upper layers can use generic operations like “reset”, “setup link”, “read PHY reg”, and “check link”.

Risks / notable behavior:
- Many routines are timing-sensitive and hardware-sequenced; sleeps, flushes, and repeated sticky-register reads are integral correctness requirements.
- Some “wait” helpers (`e1000_wait_autoneg()`, `e1000_get_auto_rd_done()`, `e1000_get_phy_cfg_done()`) always return success even on timeout-like conditions in this implementation, so callers may treat incomplete hardware progress as success.
- `e1000_check_for_link()` returns `-E1000_ERR_CONFIG` when forced-speed copper link is active after successful status processing; that is surprising and worth tracing in callers.
- Large amount of behavior is keyed off `hw->mac_type`, `hw->phy_type`, and mutable flags like `phy_reset_disable`, `autoneg_failed`, `speed_downgraded`; state bugs would be easy to introduce.
- EEPROM/PHY access uses global locks, so cross-port or cross-instance contention semantics matter.

Study notes:
- Read this file by subsystem, not top-to-bottom: identification → reset/init → media/link setup → PHY access → EEPROM access → diagnostics/workarounds.
- The main control flow is `set mac/media/phy` → `reset_hw` → `init_hw` → `setup_link` → periodic `check_for_link`.
- Copper and fiber/serdes logic diverge early; CE4100 also diverges in PHY/EERPOM transport.
- The code preserves legacy silicon errata in-place; magic register writes are usually workarounds, not generic configuration.
