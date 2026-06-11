# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/rtl8225se.h

Source group: `group-002854-096001ce2f86`
Grouped report: `Docs/researches/groups/group-002854-096001ce2f86_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/rtl8225se.h`
Purpose: Local definitions for RTL8225-SE support on RTL8187SE/RTL8180-family hardware.

Important symbols/configuration:
- Analog power constants: `RTL8225SE_ANAPARAM_ON/OFF`, `RTL8225SE_ANAPARAM2_ON/OFF`, `RTL8225SE_ANAPARAM3`.
- `enum rtl8187se_power_state` names the radio power states.
- Inline helpers `rtl8225se_write_phy_ofdm()` and `rtl8225se_write_phy_cck()` wrap `rtl8180_write_phy()`, with CCK writes OR-ing `0x10000`.

Dependencies/integration:
- Declares the RF entry points consumed by the parent driver: `rtl8187se_detect_rf()`, `rtl8225se_rf_init()`, `rtl8225se_rf_stop()`, `rtl8225se_rf_set_channel()`.
- Includes a declaration for `rtl8225se_rf_conf_erp()` but no definition is visible in this subset.

Risks:
- Header exposes magic analog constants without local documentation beyond brief comments.
- The undeclared-in-subset `rtl8225se_rf_conf_erp()` is a visible integration point to verify elsewhere.

Study notes:
- This header is thin; the main value is mapping PHY write intent and analog power-state constants back to the implementation in `rtl8225se.c`.
