# Research: sources/bpf-next/drivers/media/tuners/e4000_priv.h

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/tuners/e4000_priv.h`
- Purpose: private E4000 state and register-programming lookup tables.
- Important symbols: `struct e4000_dev` stores I2C/regmap, frontend/subdev/control state, active flag, and tuned frequency/bandwidth; tables `e4000_pll_lut`, `e400_lna_filter_lut`, `e4000_band_lut`, `e4000_if_filter_lut`, `e4000_if_gain_lut` drive most tuning decisions.
- Dependencies: regmap, V4L2 controls/subdev, math64 helpers.
- Integration role: data model consumed by `e4000.c`.
- Risks: tuning behavior is table-defined, so wrong table entries would manifest as silent RF misprogramming; note the typo-like table name `e400_lna_filter_lut` versus `e4000_*`.
- Study notes: this file is the authoritative source for band/frequency segmentation.
