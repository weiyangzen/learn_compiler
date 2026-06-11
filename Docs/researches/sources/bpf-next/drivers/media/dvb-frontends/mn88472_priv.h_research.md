# Research: sources/bpf-next/drivers/media/dvb-frontends/mn88472_priv.h

Source group: `group-002118-c0071b0fc8c9`
Grouped report: `Docs/researches/groups/group-002118-c0071b0fc8c9_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/mn88472_priv.h`
- Purpose: private definitions for MN88472 implementation.
- Important symbols: firmware filename constant `MN88472_FIRMWARE` and `struct mn88472_dev`, which stores the three I2C clients/regmaps, frontend, maximum write size, clock, and active/TS-mode/TS-clock flags.
- Dependencies/integration: includes firmware, regmap, int_log, and the public header.
- Risks: bitfield-like state is stored as unsigned ints, so semantics are simple but not especially type-safe.
- Study notes: this is mainly lifecycle state; register definitions are not centralized here, unlike some older drivers.
