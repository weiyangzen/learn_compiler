# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/Kconfig

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/Kconfig`
Purpose: build-time configuration for the older/full `rkisp1` ISP driver. Important configuration: `VIDEO_ROCKCHIP_ISP1` depends on `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, and `OF`, selects media-controller, subdev API, vb2 backends, `GENERIC_PHY_MIPI_DPHY`, and `V4L2_ISP`.

Integration/study notes: this is the entry point enabling `rockchip-isp1` as built-in or module; selected symbols show the driver spans subdev media graphs, DMA-contig capture, vmalloc metadata paths, and MIPI D-PHY control.
