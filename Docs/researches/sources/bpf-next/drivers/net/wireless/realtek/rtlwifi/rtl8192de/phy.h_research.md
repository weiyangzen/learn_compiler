# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/phy.h

Source group: `group-002868-703b851e64a7`
Grouped report: `Docs/researches/groups/group-002868-703b851e64a7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/phy.h`
- Purpose: public interface and constants for the 8192DE PHY layer.
- Important symbols/config: command table sizing (`MAX_PRECMD_CNT`, `MAX_RFDEPENDCMD_CNT`, `MAX_POSTCMD_CNT`), IQK register counts, EEPROM layout offsets (`CT_OFFSET_*`), `enum swchnlcmd_id`, and `struct swchnlcmd`.
- Dependencies: types and enums from mac80211 and rtlwifi common headers; function declarations are consumed by `sw.c`, `rf.c`, `trx.c`, and peer driver files.
- Integration role: defines the callable PHY surface used by HAL ops and channel/power-management logic.
- Risks: the prototype `rtl92c_phy_config_rf_with_feaderfile` appears typoed and mismatched with the implemented `rtl92d_phy_config_rf_with_headerfile`, which is a maintenance hazard if referenced.
- Study notes: the header is a good map for major PHY responsibilities: init, RF config, bandwidth/channel switching, power, and calibrations.
