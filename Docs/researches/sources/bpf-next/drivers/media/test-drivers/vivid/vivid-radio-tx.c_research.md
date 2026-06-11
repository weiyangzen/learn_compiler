# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-radio-tx.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-radio-tx.c`
Implements radio transmitter block-I/O RDS write/poll plus modulator get/set. `vivid_radio_tx_write()` enforces single-owner access, rate-limits writes based on simulated RDS block time, and when loopback is active copies valid transmitted blocks into the shared RDS generator buffer used by the receiver path. Dependencies are V4L2 RDS and modulator ABI plus shared radio state. Risk is mostly semantic: block-I/O mode bypasses higher-level control validation and only matters when TX RDS subchannels/loopback are enabled.
