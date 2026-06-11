# Research: sources/bpf-next/drivers/media/radio/radio-si476x.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-si476x.c`
- Purpose: full-featured V4L2 radio frontend for SI4761/64/68 chips managed through the SI476x MFD core, including AM/FM mode switching, hardware seek, RDS readout, controls, and debugfs.
- Key symbols/config: `struct si476x_radio_ops` abstracts FM vs AM command sets; `si476x_ctrls[]` defines custom controls for thresholds, harmonics, diversity, and inter-chip link; `si476x_radio_change_func()` power-cycles the core when switching AM/FM functions; file ops read RDS blocks from `core->rds_fifo`.
- Dependencies/integration: depends on `media/drv-intf/si476x.h`, `si476x-core` MFD/regmap services, V4L2 controls/events, debugfs, and platform-device registration.
- Risks/study notes: several debugfs readers use `radio->ops->rds_blckcnt` as a generic capability gate, which looks like a copy/paste mistake for `agc_status`/`rsq_status`; probe/remove/free paths call `v4l2_ctrl_handler_free(radio->videodev.ctrl_handler)` even though the handler is stored in `radio->ctrl_handler`, which is a likely bug/leak; overall this is the most architecture-heavy file in the set.
