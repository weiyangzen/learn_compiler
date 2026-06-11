# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/Makefile

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/Makefile`
Purpose: object list for the `rockchip-isp1` module. Important configuration: `rockchip-isp1-y` aggregates capture/common/csi/dev/isp/resizer/stats/params objects, with `rkisp1-debug.o` added under `CONFIG_DEBUG_FS`.

Integration/study notes: the Makefile makes the component split explicit; `rkisp1-debug.c` is optional and purely debugfs-facing.
