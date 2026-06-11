# Research: sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e_ethtool.c

Source group: `group-002396-08b0e7c92da5`
Grouped report: `Docs/researches/groups/group-002396-08b0e7c92da5_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e_ethtool.c`
Purpose: ethtool support for `atl1e`, including link settings, register/EEPROM access, WoL, and driver info.
Important symbols/configuration: `atl1e_get/set_link_ksettings`, `atl1e_get/set_eeprom`, and `atl1e_ethtool_ops`. Integration depends on PHY/EEPROM helpers from `atl1e_hw.c` and driver state in `atl1e.h`.
Risks/study notes: EEPROM read loop has the same likely off-by-one pattern as `atl1c`; `set_wol` rejects multicast/broadcast/unicast despite getter decoding them; and link-setting code mixes ethtool advertising state with driver-local `ADVERTISE_*` masks, which is easy to misread and worth checking against the missing `atl1e_main.c`.
