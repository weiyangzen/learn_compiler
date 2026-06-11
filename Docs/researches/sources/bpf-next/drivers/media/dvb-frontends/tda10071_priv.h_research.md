# Research: sources/bpf-next/drivers/media/dvb-frontends/tda10071_priv.h

Source group: `group-002127-d5a718fd6be2`
Grouped report: `Docs/researches/groups/group-002127-d5a718fd6be2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/tda10071_priv.h`
Purpose/integration: private header for the TDA10071 driver, defining device state, firmware command IDs, modcod lookup table, register-mask helper struct, and command buffer shape. It is central to the firmware protocol layer.
Important symbols/configuration: `struct tda10071_dev`, `TDA10071_MODCOD[]`, `TDA10071_FIRMWARE`, `CMD_*` constants, and `struct tda10071_cmd`. Risks/study notes: `TDA10071_MODCOD` includes `FEC_AUTO` entries for DVB-S and DVB-S2 that both map to generic firmware modes; this table effectively bounds all accepted tuning combinations.
