# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_demod.c

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_demod.c`
- Purpose: fake DVB demodulator implementing frontend ops, signal/lock simulation, and simple quality-stat reporting.
- Key symbols: CNR lookup tables by delivery system, `vidtv_match_cnr_s()`, `vidtv_demod_read_status()`, `vidtv_demod_set_frontend()`, `vidtv_demod_ops`, I2C driver probe/remove.
- Integration/risk/study notes: depends on tuner ops for RF strength and on `vidtv_demod_config` probabilities passed through platform data; several satellite control ops are stubbed; visible oddities include probe using a `struct vidtv_tuner_config *` name while copying into `state->config`, and `read_signal_strength()` returning `.uvalue` even though stats are updated via signed dB `.svalue`.
