# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/ethtool.c

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/ethtool.c`
- Purpose: ethtool support for firmware version, EEPROM access, mesh stats hooks, and Wake-on-LAN settings.
- Important symbols: `lbs_ethtool_get_drvinfo`, `lbs_ethtool_get_eeprom`, `lbs_ethtool_get_wol`, `lbs_ethtool_set_wol`, exported `lbs_ethtool_ops`.
- Dependencies: command layer for EEPROM reads, mesh ethtool helpers when mesh is enabled.
- Integration role: small management interface over existing driver state/firmware commands.
- Risks: EEPROM access is bounded by fixed `LBS_EEPROM_LEN=16384` assumption noted in comments; if hardware differs, reporting/reads would be wrong.
