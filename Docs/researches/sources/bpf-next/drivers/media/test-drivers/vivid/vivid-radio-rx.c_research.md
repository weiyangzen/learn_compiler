# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-radio-rx.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-radio-rx.c`
Implements radio receiver read/poll/tuner/seek paths. `vivid_radio_rx_read()` provides block-I/O RDS with single-owner semantics, timing-based block release, alternate-text regeneration, and random corruption/drop behavior derived from signal quality; tuner capabilities in `vivid_radio_rx_g_tuner()` are synthesized from live controls and current receive conditions. Dependencies are `vivid-radio-common`, `vivid-rds-gen`, V4L2 tuner/RDS ABI, and the device mutex. Visible risk: `vivid_radio_rx_s_hw_freq_seek()` validates bounds and computes the next channel, but in the shown code it never writes the new frequency back to device state.
