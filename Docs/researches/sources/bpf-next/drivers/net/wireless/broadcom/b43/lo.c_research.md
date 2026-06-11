# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/lo.c

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/lo.c`
- **Purpose:** G-PHY local oscillator calibration and maintenance logic, including DC lookup-table refresh for hardware power control.
- **Important symbols/config:** Calibration search/manipulation functions (`b43_calibrate_lo_setting()`, `b43_get_calib_lo_settings()`, `b43_lo_g_adjust()`), measurement helpers (`lo_measure_feedthrough()`, `lo_measure_txctl_values()`, `lo_measure_gain_values()`), maintenance entry points (`b43_lo_g_maintenance_work()`, `b43_lo_g_init()`, `b43_lo_g_cleanup()`), and DC-table update path `b43_gphy_dc_lt_init()`.
- **Integration role:** This is an RF calibration subsystem used by G-PHY hardware to minimize LO leakage and maintain transmit quality as attenuation/power settings change.
- **Dependencies:** Depends on PHY/radio helpers from unseen code (`b43_phy_*`, `b43_radio_*`, `b43_mac_suspend/enable`, channel switching, dummy transmission, attenuation comparators). Uses SHM for power-vector reads and SPROM boardflags for analog path quirks.
- **Behavioral notes:** Calibration results are cached per `(bbatt, rfatt)` pair in a linked list with expiry; hardware-power-control devices also maintain a 32-entry DC lookup table mirrored into PHY registers.
- **Risks:** This is highly hardware-specific analog tuning code with many magic values, revision checks, and timing delays. Small changes can degrade RF behavior rather than fail obviously. Some assertions/comments explicitly note quirks or unresolved cases.
- **Study notes:** The central pattern is “save hardware state -> force measurement mode -> probe feedthrough across candidate settings -> cache best `(I,Q)` pair -> restore state”. Start with `b43_calibrate_lo_setting()`.
