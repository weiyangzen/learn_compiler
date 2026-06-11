# Research: sources/bpf-next/drivers/media/dvb-frontends/stb6100_proc.h

Source group: `group-002122-7529cc02ff08`
Grouped report: `Docs/researches/groups/group-002122-7529cc02ff08_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stb6100_proc.h`
- Purpose: Same wrapper pattern as `stb6100_cfg.h`, but with optional `frontend_ops->i2c_gate_ctrl()` around tuner accesses.
- Important symbols: `stb6100_get_freq`, `stb6100_set_freq`, `stb6100_get_bandw`, `stb6100_set_bandw`.
- Dependencies: DVB frontend/tuner ops plus demod-provided I2C gate control.
- Integration role: Suitable for demods where tuner traffic must pass through a gated I2C bridge.
- Risks: Gate close is skipped on early error paths; wrappers still depend on the tuner’s combined `set_params()` behavior and mutate `dtv_property_cache` in place.
- Study notes: Compared with `stb6100_cfg.h`, the only substantive difference is gate control. This split suggests board-specific integration styles elsewhere in the tree.
