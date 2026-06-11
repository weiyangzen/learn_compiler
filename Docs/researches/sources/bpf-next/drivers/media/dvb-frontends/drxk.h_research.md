# Research: sources/bpf-next/drivers/media/dvb-frontends/drxk.h

Source group: `group-002114-af91b18f7b27`
Grouped report: `Docs/researches/groups/group-002114-af91b18f7b27_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/drxk.h`
Purpose: separate public configuration/attach header for the DRX-K demodulator family. It is adjacent to DRXD but not used by the DRXD implementation shown here.

Important symbols/configuration:
- `struct drxk_config` exposes board integration knobs:
  - transport mode: `parallel_ts`, `dynamic_clk`
  - bus topology: `single_master`, `no_i2c_bridge`
  - error-pin config: `enable_merr_cfg`
  - antenna GPIO routing: `antenna_gpio`, `antenna_dvbt`
  - electrical/I2C limits: `mpeg_out_clk_strength`, `chunk_size`
  - firmware selection: `microcode_name`
  - compatibility knob: `qam_demod_parameter_count`, with auto-detect when `<= 0`
- `drxk_attach()` is the exported constructor, guarded by `CONFIG_DVB_DRXK`.

Dependencies:
- Linux types/I2C headers
- DVB frontend type via the attach prototype

Integration role:
- Board drivers use this as the attach-time ABI for DRX-K hardware, analogous to `drxd.h` for DRXD.
- The extensive field comments document board-level behavior more clearly than the DRXD header.

Risks:
- The meaning of antenna GPIO polarity is subtle and easy to misconfigure.
- `qam_demod_parameter_count` encodes firmware-version-specific protocol behavior; wrong values would likely break tuning commands.
- `chunk_size` directly affects I2C transaction sizing and must match adapter/hardware limits.

Study notes:
- This file is purely interface/documentation; no implementation is visible in the provided subset.
- Compared with `drxd.h`, it has stronger inline documentation and a richer firmware/protocol compatibility surface.
