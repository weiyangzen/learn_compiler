# Research: sources/bpf-next/drivers/media/dvb-frontends/lgdt330x.c

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lgdt330x.c`
Shared driver for older LGDT3302/LGDT3303 VSB/QAM demods, with chip-specific init/reset/status/SNR handling behind a common `struct lgdt330x_state`. It uses byte-addressed I2C register access, per-chip init tables, modulation-specific mode programming in `lgdt330x_set_parameters()`, and DVBv5 stat population for CNR and block counters.

Dependencies are DVB core, `linux/int_log.h`, and a spawned `i2c_client` created by `lgdt330x_attach()`; the driver also exposes `get_dvb_frontend` back into platform config. Risks/study notes: lots of hardcoded register tables, LGDT3303-only modulation setup branches, several error paths only warn, and statistics/block-count math is approximate with explicit FIXME comments.
