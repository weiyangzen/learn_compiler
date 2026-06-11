# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/Makefile

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/Makefile`
- Purpose: builds the vidtv virtual tuner, demod, and bridge modules.
- Key symbols: split object groups `dvb-vidtv-tuner-objs`, `dvb-vidtv-demod-objs`, `dvb-vidtv-bridge-objs`.
- Integration/risk/study notes: `dvb-vidtv-bridge` aggregates most TS/PSI/mux/channel logic; tuner and demod are separate I2C-style modules loaded by the bridge.
