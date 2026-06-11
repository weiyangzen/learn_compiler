# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_hal.h

Source group: `group-002790-aab9ff428055`
Grouped report: `Docs/researches/groups/group-002790-aab9ff428055_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_hal.h`
- Purpose: public PHY HAL header exported upward to the rest of `brcmsmac`.
- Important symbols/configuration: radio ID masks/constants (`IDCODE_*`, `BCM2055/2056/2057/2064_*`), periodic-calibration reason/mode constants, hold/mute/noise constants, tx-power sizing constants, `struct txpwr_limits`, `struct tx_power`, `struct brcms_chanvec`, and `struct shared_phy_params`.
- Dependencies: includes common Broadcom utility headers and `phy_shim.h`; relies on types such as `struct brcms_phy_pub`, `struct bcma_device`, `struct d11rxhdr`, and `struct wiphy` defined elsewhere.
- Integration role: defines the stable callable surface for PHY attach/init/channel/power/RSSI operations. Higher layers should only need this interface plus the opaque `brcms_phy_pub`.
- Risks: numeric macro values are ABI-like within the driver and must stay aligned with implementation and firmware expectations. `struct tx_power` sizing is tightly coupled to `WL_TX_POWER_RATES`; `phy_cmn.c` has a compile-time guard showing this dependency.
- Study notes: use this file as the index of externally visible PHY services, then map each prototype into `phy_cmn.c` or backend files to separate generic vs backend-specific behavior.
