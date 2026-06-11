# Research: sources/bpf-next/drivers/media/dvb-frontends/mn88473_priv.h

Source group: `group-002118-c0071b0fc8c9`
Grouped report: `Docs/researches/groups/group-002118-c0071b0fc8c9_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/mn88473_priv.h`
- Purpose: private state and firmware definition for MN88473.
- Important symbols: `MN88473_FIRMWARE` and `struct mn88473_dev` with three bank clients/regmaps, frontend, write-size cap, active flag, and clock rate.
- Dependencies/integration: includes `math64`, firmware, regmap, and the public header.
- Risks: like MN88472, only minimal abstraction exists around the banked register map, so the `.c` file carries most register semantics directly.
- Study notes: this private header is intentionally small; the implementation is register-table driven.
