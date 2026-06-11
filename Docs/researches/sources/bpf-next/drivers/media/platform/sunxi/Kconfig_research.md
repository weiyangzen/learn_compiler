# Research: sources/bpf-next/drivers/media/platform/sunxi/Kconfig

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/Kconfig`
Purpose: top-level Kconfig aggregator for Allwinner/Sunxi media platform drivers. It exposes no symbols itself; it only `source`s per-block Kconfig files for `sun4i-csi`, `sun6i-csi`, `sun6i-mipi-csi2`, `sun8i-a83t-mipi-csi2`, `sun8i-di`, and `sun8i-rotate`. Integration role is menu composition only; study note: feature enablement and dependency rules live entirely in the included child Kconfigs.
