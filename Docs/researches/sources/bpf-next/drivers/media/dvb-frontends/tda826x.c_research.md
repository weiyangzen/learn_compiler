# Research: sources/bpf-next/drivers/media/dvb-frontends/tda826x.c

Source group: `group-002127-d5a718fd6be2`
Grouped report: `Docs/researches/groups/group-002127-d5a718fd6be2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/tda826x.c`
Purpose/integration: tuner driver for Philips TDA8262/TDA8263 DVB-S tuners, attached to an existing frontend with optional loopthrough handling. It implements sleep, tuning, and cached frequency readback.
Important symbols/configuration: `tda826x_priv`, `tda826x_set_params()` computing MHz-based divider and analog bandwidth from symbol rate, and `tda826x_attach()` which probes presence by reading two bytes through the frontend’s I2C gate. Risks/study notes: bandwidth formula is approximate and hardcoded for 0.35 rolloff, tuner programming is pure magic constants, and attach assumes the readback status bit layout without chip-ID verification.
