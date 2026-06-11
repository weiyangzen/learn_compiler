# Research: sources/bpf-next/drivers/media/i2c/s5kjn1.c

Source group: `group-002149-7550e2e488d0`
Grouped report: `Docs/researches/groups/group-002149-7550e2e488d0_research.md`

## `sources/bpf-next/drivers/media/i2c/s5kjn1.c`
- Purpose: Modern CCI/regmap-based Samsung `S5KJN1` driver with runtime PM, static mode tables, standard controls, and streaming hooks.
- Important symbols/config:
  - Fixed hardware assumptions: 4 CSI-2 lanes, 24 MHz MCLK, one link frequency (`700 MHz`).
  - Two supported modes with different timing/exposure margins.
  - Register programming split between a common `init_array_setting` and per-mode `cci_reg_sequence` tables.
  - Unlike `s5k3m5`, orientation is written immediately through `S5KJN1_REG_ORIENTATION`, not bundled into stream-on.
- Dependencies/integration:
  - Same modern sensor stack as `s5k3m5`: CCI regmap, V4L2 subdev state, fwnode hardware config checks, runtime PM, async sensor registration.
  - Optional regulators are individually acquired and conditionally enabled/disabled.
- Risks:
  - `s5kjn1_get_selection()` has the same apparent typo as `s5k3m5`: `height` is filled from `mode->width`.
  - Optional-supply power sequencing is asymmetric and timing-sensitive; edits here need care because delays are part of the contract.
  - Large opaque init/mode tables dominate actual sensor behavior.
- Study notes:
  - Structurally very similar to `s5k3m5`; compare them to see what is standardized versus sensor-specific.
  - The exposure-margin-per-mode pattern is a useful detail when studying VBLANK/exposure coupling.
