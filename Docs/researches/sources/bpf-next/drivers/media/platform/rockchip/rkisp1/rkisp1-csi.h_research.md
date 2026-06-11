# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-csi.h

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-csi.h`
Purpose: declares CSI init/cleanup, registration, and sensor-linking helpers for the `rkisp1` driver. Important symbols are `rkisp1_csi_{init,cleanup,register,unregister,link_sensor}`.

Dependencies/integration: used by `rkisp1-dev.c` to optionally enable the internal CSI block on featureful SoCs. Study note: no data structures are exposed here beyond forward declarations, keeping CSI internals private.
