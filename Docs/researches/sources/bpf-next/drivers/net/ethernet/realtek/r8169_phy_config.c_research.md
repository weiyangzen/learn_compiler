# Research: sources/bpf-next/drivers/net/ethernet/realtek/r8169_phy_config.c

Source group: `group-002631-e8c4298ffa59`
Grouped report: `Docs/researches/groups/group-002631-e8c4298ffa59_research.md`

## `sources/bpf-next/drivers/net/ethernet/realtek/r8169_phy_config.c`
Purpose: per-MAC-version PHY tuning layer for the `r8169` driver. It packages Realtek-specific paged/extpage/MMD register sequences, EEE tuning, ALDPS/10M PLL handling, and firmware-trigger timing into a single dispatch function used during PHY initialization.

Important symbols/configuration:
- Access helpers abstract PHY register spaces: `r8168d_modify_extpage()`, `r8168d_phy_param()`, `r8168g_phy_param()`, `rtl8125_phy_param()`, and batch writer `rtl_writephy_batch()`.
- `r8169_hw_phy_config()` is the public dispatch table keyed by `enum mac_version`.
- EEE helpers are grouped by family: `rtl8168f_config_eee_phy()`, `rtl8168g_config_eee_phy()`, `rtl8168h_config_eee_phy()`, `rtl8125_*_config_eee_phy()`.
- Some families gate firmware application on PHY state, notably `rtl8168d_apply_firmware_cond()`.

Dependencies:
- Linux PHY APIs, page helpers, MMD accessors, and sleeps/delays.
- `r8169.h` for `struct rtl8169_private`, `enum mac_version`, and firmware/EEPROM helper declarations.
- Calls back into main-driver functionality through `r8169_apply_firmware()`, `rtl8168d_efuse_read()`, and `rtl8168h_2_get_adc_bias_ioffset()`.

Integration role:
- `rtl8169_init_phy()` in `r8169_main.c` calls `r8169_hw_phy_config(tp, phydev, tp->mac_version)` before generic reset/speed handling.
- This file is the PHY-side companion to the MAC startup tables in `r8169_main.c`; together they define the per-chip bring-up recipe.
- It also encodes policy around EEE/ALDPS/green Ethernet behavior that higher-level ethtool operations later expose.

Risks:
- Most routines are vendor magic sequences with minimal semantic naming; accidental reordering or omission can be hardware-fatal but hard to validate from code alone.
- Many helpers depend on temporary page selection and raw `__phy_*` access; page restore/lock discipline is critical.
- Firmware application is interleaved with register writes and, for some chips, conditional on specific PHY register values, so bring-up timing is fragile.
- Case coverage is sparse for some MAC versions (`NULL` entries mean no extra PHY config), so version mapping must stay aligned with `r8169_main.c`.

Study notes:
- Start from `r8169_hw_phy_config()` and follow the function selected for the MAC version you care about.
- Separate families mentally: legacy 8169/8168c-d, EEE-era 8168e-h/8411/8117, and 2.5G+ parts (`8125/8126/8127`).
- Repeated patterns are informative: many newer chips do `r8169_apply_firmware()` first, then force 10M/GPHY modes, disable ALDPS, and patch EEE behavior.
