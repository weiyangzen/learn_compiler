# Research: sources/bpf-next/drivers/net/phy/davicom.c

Source group: `group-002693-9b00589ca3b9`
Grouped report: `Docs/researches/groups/group-002693-9b00589ca3b9_research.md`

## `sources/bpf-next/drivers/net/phy/davicom.c`
- Purpose: Davicom DM9161/DM9131 10/100 PHY driver with interface-mode init, interrupt handling, and a custom AN/isolation sequence.
- Important symbols/config: `dm9161_config_init()` isolates the PHY, programs MII vs RMII in `MII_DM9161_SCR`, clears 10BT config, then reenables autoneg. `dm9161_config_intr()` uses `MII_DM9161_INTR` mask bits; `dm9161_handle_interrupt()` filters on change bits.
- Dependencies: plain phylib, no vendor helper layer.
- Integration role: supports several DM9161 revisions plus DM9131. Only DM9161 variants get the special `config_init/config_aneg`; DM9131 only wires interrupt support.
- Risks: both init and AN config isolate the PHY first; if upper layers assume uninterrupted connectivity during reconfiguration, link flaps are inherent. RMII/MII selection is strict and returns `-EINVAL` for anything else.
- Study notes: another legacy driver with broad header includes. The actual logic is compact and focused on a few vendor registers.
