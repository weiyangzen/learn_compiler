# Research: sources/bpf-next/drivers/media/dvb-frontends/nxt200x.c

Source group: `group-002119-92436004e0fa`
Grouped report: `Docs/researches/groups/group-002119-92436004e0fa_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/nxt200x.c`
Driver for Nextwave NXT2002/NXT2004 ATSC/QAM demods, centered on `struct nxt200x_state` and chip-specific init/tuning flows chosen after a probe-time ID read in `nxt200x_attach()`. Major logic includes raw and “multi-register” I2C access, firmware CRC/upload for each chip, microcontroller stop/start control, tuner programming through either passthrough or direct I2C, and frontend setup/status/statistics (`nxt200x_setup_frontend_parameters`, `nxt200x_read_*`). It depends on board callbacks from `nxt200x_config`, firmware files requested at init, and tuner ops from the attached tuner frontend. Risks/study notes: many magic register sequences are undocumented, error handling is inconsistent and often ignores helper returns, several comments admit guesses or lack of test coverage, and the chip split between NXT2002/NXT2004 changes register semantics in subtle ways.
