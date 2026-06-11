# Research: sources/bpf-next/drivers/media/dvb-frontends/mt352_priv.h

Source group: `group-002118-c0071b0fc8c9`
Grouped report: `Docs/researches/groups/group-002118-c0071b0fc8c9_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/mt352_priv.h`
- Purpose: private MT352 register map and helpers.
- Important symbols: register enum covers status/interrupt/TPS/AGC/channel/control space; `ID_MT352` identifies the chip; `msb()`/`lsb()` helpers and `IF_FREQUENCYx6` support frequency calculations.
- Dependencies/integration: heavily used by `mt352.c` for symbolic register references.
- Risks: the constant `IF_FREQUENCYx6` bakes in a default IF assumption used by `mt352_get_parameters()`, so returned frequency depends on this legacy model.
- Study notes: start here when decoding `mt352_set_parameters()` buffer layout and `mt352_get_parameters()` reverse mapping.
