# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-radio-common.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-radio-common.c`
Shared radio RX/TX support: band tables for AM/FM/SW, frequency get/set helpers, signal-quality estimation, and RDS generator initialization. `vivid_radio_s_frequency()` clamps a requested frequency into the appropriate band, then recomputes signal quality and reinitializes RDS state; `vivid_radio_rds_init()` either mirrors TX controls into RX-looped RDS or synthesizes defaults with `vivid_rds_gen_fill()` / `vivid_rds_generate()`. Dependencies are V4L2 tuner ABI, RDS generator code, and live control objects. The main coupling/risk is that RX behavior depends heavily on current TX frequency/subchannels and whether loopback or alternate-text mode is active.
