# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/phy_common.c

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/phy_common.c`
Purpose: shared PHY/RF plumbing: raw RF serial read/write, PHY register-definition setup, TX power selection, RF env control, calibration state save/restore, IQK bookkeeping, IO pause/resume hooks, and MAC/PHY mode configuration.

Important symbols/configuration: low-level accessors `_rtl92d_phy_rf_serial_read/_write`, exported `rtl92d_phy_query_rf_reg()` and `rtl92d_phy_set_rf_reg()`, channel lookup table `channel_all`, and mode/config helpers like `rtl92d_phy_config_macphymode_info()`. Calibration support includes IQK reset, ADDA/MAC save helpers, curve-index calculation, and scan-time IO commands.

Dependencies/integration: used by both common DM/rate/power code and the PCI variant PHY init path. Relies on `reg.h` register map, RF type/band enums, and external PHY init/calibration routines not shown here.

Risks/study notes: channel indexing is nontrivial because `channel_all` mixes 2.4 GHz and 5 GHz channels; several helpers use “place” indexes rather than channel numbers. `rtl92d_get_chnlgroup_fromarray()` expects an index into `channel_all`, not a raw channel number.
