# Research: sources/bpf-next/sound/soc/codecs/tas571x.h

Source group: `group-004322-a3f36f5bf602`
Grouped report: `Docs/researches/groups/group-004322-a3f36f5bf602_research.md`

## `sources/bpf-next/sound/soc/codecs/tas571x.h`
- Purpose: register map and coefficient register definitions for the TAS571x/TAS57xx family driver.
- Important symbols/configuration: core control registers (`TAS571X_*_REG`), soft-mute and shutdown bitfields, and large blocks of 20-byte biquad register addresses for TAS5707, TAS5717, and TAS5733.
- Dependencies: consumed directly by `tas571x.c`; no standalone behavior.
- Integration role: provides the per-variant symbolic register addresses that back both regmap defaults and userspace-exposed coefficient controls.
- Risks: because coefficient register ranges are exposed directly to userspace, any wrong macro here corrupts DSP programming rather than just a mixer label.
- Study notes: the header shows why `tas571x.c` needs custom multiword I/O: many DSP coefficient registers are logically 20-byte payloads mapped at single register indices.
