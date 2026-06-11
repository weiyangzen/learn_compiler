# Research: sources/bpf-next/drivers/staging/media/tegra-video/vip.c

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/media/tegra-video/vip.c`
Purpose: common Tegra VIP bridge-subdevice implementation for parallel video input.

- Important symbols: helper conversions between host1x client, VIP channel, and VIP device; `tegra_vip_channel_of_parse()` validates a 2-pad parallel-bus endpoint; `tegra_vip_enable_stream()` runtime-resumes the VIP block, invokes SoC `vip_start_streaming()`, then starts the previous subdevice in the pipeline.
- Dependencies: host1x, PM runtime, OF graph, V4L2 fwnode/subdev/media APIs, and SoC ops from `vip.h`.
- Integration role: provides the bridge entity used between upstream parallel decoder/sensor subdevices and the VI video node on SoCs that support VIP.
- Risks: stream-off ignores upstream `s_stream` errors; OF parsing assumes exactly one endpoint at `(0,0)` and exactly two pads.
- Study notes: unlike CSI, VIP has a single embedded channel object per device and no per-port dynamic allocation.
