# Research: sources/bpf-next/drivers/media/radio/si470x/radio-si470x-common.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/si470x/radio-si470x-common.c`
- Purpose: shared Si470x radio logic used by both USB and I2C backends: frequency math, power up/down, hardware seek, V4L2 ioctls/controls, and RDS read/poll paths.
- Key symbols/config: module params `space`, `de`, `tune_timeout`, `seek_timeout`; `bands[]` encodes three FM regions; `si470x_start()/stop()`, `si470x_set_freq()`, `si470x_set_seek()`, and `si470x_rds_on()` are the core transport-agnostic routines.
- Dependencies/integration: depends on `radio-si470x.h` for register layout and `struct si470x_device` callbacks (`get_register`, `set_register`, transport-specific open/release/querycap`); exports `si470x_set_freq`, `si470x_start`, `si470x_stop`, `si470x_ctrl_ops`, and `si470x_viddev_template`.
- Risks/study notes: tuning/seek completion uses a completion updated by backend interrupt paths; RDS producer/consumer indices are manipulated without explicit locking in this file; `si470x_set_chan()` silently returns 0 if the radio is not enabled/unmuted, so “successful” retunes can be dropped when powered down.
