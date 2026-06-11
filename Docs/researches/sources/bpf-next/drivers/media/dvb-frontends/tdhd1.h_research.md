# Research: sources/bpf-next/drivers/media/dvb-frontends/tdhd1.h

Source group: `group-002127-d5a718fd6be2`
Grouped report: `Docs/researches/groups/group-002127-d5a718fd6be2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/tdhd1.h`
Purpose/integration: board-specific static glue for the ALPS TDHD1-204A tuner/demod combination, supplying a pre-filled `tda1004x_config` and a tuner `set_params` routine for the board’s PLL. It is a header-only board fragment rather than a driver module.
Important symbols/configuration: `alps_tdhd1_204a_config`, forward declaration for `alps_tdhd1_204_request_firmware()`, and `alps_tdhd1_204a_tuner_set_params()` which programs tuner address `0x61` using frontend property frequency. Risks/study notes: this helper directly toggles the demod I2C gate but never closes it on success, so the surrounding caller must manage gate state; supported frequency bands are narrowly hardcoded.
