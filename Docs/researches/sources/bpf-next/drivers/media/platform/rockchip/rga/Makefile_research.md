# Research: sources/bpf-next/drivers/media/platform/rockchip/rga/Makefile

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rga/Makefile`
Build file for the Rockchip RGA driver, linking `rga.o`, `rga-hw.o`, and `rga-buf.o` into `rockchip-rga.o` behind `CONFIG_VIDEO_ROCKCHIP_RGA`. This mirrors the code split cleanly: core V4L2/device logic, hardware command generation, and buffer/MMU preparation.
