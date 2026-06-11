# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/qt202x_phy.c

Source group: `group-002640-014b7d991b8f`
Grouped report: `Docs/researches/groups/group-002640-014b7d991b8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/qt202x_phy.c`
Purpose: AMCC/Quake QT2022/QT2025 PHY backend implementing probe/init/reconfigure/poll/module-EEPROM access and a QT2025C-specific firmware/mode-management path.

Important symbols/configuration: `QT202X_REQUIRED_DEVS` and `QT202X_LOOPBACKS` define the supported MDIO devices and loopbacks. `struct qt202x_phy_data` tracks prior PHY mode, QT2025C bug state, timer, and decoded firmware version. QT2025C support adds heartbeat/status polling (`qt2025c_wait_heartbeat()`, `qt2025c_wait_fw_status_good()`, `qt2025c_wait_reset()`), firmware restart, firmware ID decode, bug 17190 workaround, and dynamic mode switching via `qt2025c_select_phy_mode()`. Generic flows are `qt202x_reset_phy()`, `qt202x_phy_probe()`, `qt202x_phy_init()`, `qt202x_phy_poll()`, and `qt202x_phy_reconfigure()`.

Dependencies/integration role: consumes the shared MDIO helper layer, Falcon board info (`falcon_board()`), PHY mode/loopback policy from `ef4_nic`, and exposes `falcon_qt202x_phy_ops` to the generic NIC/board code. It is a concrete implementation of the `ef4_phy_operations` contract from `net_driver.h`.

Risks: this backend contains heavy hardware/firmware sequencing with many magic register writes and board-revision branches. The QT2025C mode switch intentionally reproduces boot EEPROM behavior; any missing write or delay can strand the PHY. The bug-17190 workaround actively toggles PMA/PMD loopback after persistent bad state, so it is a recovery hack rather than a pure status check.

Study notes: separate QT2025C-specific behavior from the older QT2022 path first. The file is valuable because it shows how the driver layers generic MDIO primitives, board wiring differences, firmware-health polling, and loopback/low-power policy into one PHY backend.
