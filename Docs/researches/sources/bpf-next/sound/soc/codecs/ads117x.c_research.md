# Research: sources/bpf-next/sound/soc/codecs/ads117x.c

Source group: `group-004270-61681f53b309`
Grouped report: `Docs/researches/groups/group-004270-61681f53b309_research.md`

## `sources/bpf-next/sound/soc/codecs/ads117x.c`
Purpose: simple platform codec driver for TI ADS1174/ADS1178 ADCs with no programmable registers.

Important symbols/configuration: fixed capture-only DAI (`1..32` channels, `8–48 kHz`, `S16_LE`); DAPM just declares eight analog inputs and routes all of them to `Capture`; OF matches both ads1174 and ads1178.

Dependencies/integration: no regmap, no private state, no bus transport.

Risks: channel_max is `32` while only eight input widgets are declared; that may reflect TDM aggregation expectations, but the visible analog topology only names eight sources.

Study notes: this is essentially a topology placeholder for a registerless converter.
