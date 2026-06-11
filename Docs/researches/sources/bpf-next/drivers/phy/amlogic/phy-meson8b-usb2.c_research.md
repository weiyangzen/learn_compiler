# Research: sources/bpf-next/drivers/phy/amlogic/phy-meson8b-usb2.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/amlogic/phy-meson8b-usb2.c`
- Purpose: USB2 PHY driver for Meson8/Meson8b/Meson8m2/GXBB with dual clocks, optional reset, and host-specific ACA/IDDQ handling.
- Important symbols: `phy_meson8b_usb2_match_data` toggles whether host mode should enable ACA detection. `phy_meson8b_usb2_power_on()` resets, enables `usb_general` and `usb`, sets clock/ref selections, pulses `POWER_ON_RESET`, and in host mode may enable ACA then validate `REG_ADP_BC_ACA_PIN_FLOAT`.
- Dependencies: regmap MMIO, clocks `"usb_general"` and `"usb"`, optional shared reset, USB DR mode from `of_usb_get_dr_mode_by_phy()`, generic PHY API.
- Integration role: standalone USB2 PHY whose behavior depends heavily on DT-provided controller role; it refuses probe if dual-role mode is unknown.
- Risks: failure path after ACA check powers clocks down and rearms reset, but mode assumptions remain cached. Large amount of bit definitions are unused here; only a subset is actively controlled. Device mode does not perform much explicit setup beyond shared bring-up.
- Study notes: match data matters more than compatible name alone; Meson8 lacks host ACA enable, later families enable it and validate ID detect.
