# Research: sources/bpf-next/drivers/staging/media/tegra-video/csi.h

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/media/tegra-video/csi.h`
Purpose: shared CSI data structures and SoC operation contracts.

- Important symbols: port/lane constants (`CSI_PORTS_PER_BRICK`, `CSI_LANES_PER_BRICK`, `GANG_PORTS_MAX`); `struct tegra_csi_channel` stores V4L2 subdev state, gang-port topology, active format/framerate/blanking, and optional MIPI calibration handle; `struct tegra_csi_ops` abstracts start/stop/error-recovery; `struct tegra_csi_soc` carries clocks, max channels, optional MIPI ops, and optional TPG frame-rate table.
- Dependencies: media/V4L2 async/subdev APIs, host1x, regulator/clock/MIPI types pulled transitively by users.
- Integration role: this header is the boundary between common CSI code and SoC backends, and also between CSI and VI through `to_csi_chan()` and exported helpers.
- Risks: the comment mentions `pixel_rate` in `tegra_csi_channel`, but the struct only stores `mipi` and no dedicated pixel-rate cache; code relies on querying upstream controls instead.
- Study notes: the design treats CSI as a bridge subdevice with per-channel objects, not a single monolithic capture endpoint.
