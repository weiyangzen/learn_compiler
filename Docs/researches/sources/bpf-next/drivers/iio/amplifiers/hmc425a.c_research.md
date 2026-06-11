# Research: sources/bpf-next/drivers/iio/amplifiers/hmc425a.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/amplifiers/hmc425a.c`
Shared GPIO-controlled gain amplifier driver covering `hmc425a`, `hmc540s`, `adrf5740`, and `ltc6373`, with chip-specific gain/code conversion tables in `hmc425a_chip_info_tbl`. Core symbols are the per-chip `gain_dB_to_code` / `code_to_gain_dB` callbacks, `struct hmc425a_state`, and LTC6373-only `powerdown` exposed as `ext_info`. Integration role is a platform IIO output driver using a `ctrl` GPIO array and optional `vcc-supply`; main risks are chip-specific code encodings being non-obvious, default gain constants stored as raw GPIO codes, and LTC6373 behavior diverging from the attenuator-style parts.
