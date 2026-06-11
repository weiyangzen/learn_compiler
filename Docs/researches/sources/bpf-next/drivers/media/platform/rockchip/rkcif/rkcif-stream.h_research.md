# Research: sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-stream.h

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-stream.h`
Purpose: public declarations for the generic `rkcif` stream/video-node layer. Important symbols are `rkcif_stream_pingpong()`, `rkcif_stream_{register,unregister}`, and `rkcif_stream_find_output_fmt()`.

Dependencies/integration: included by DVP/MIPI backends to attach generic stream behavior. Study note: the header exposes only coordination hooks; queueing/state logic stays internal to the `.c`.
