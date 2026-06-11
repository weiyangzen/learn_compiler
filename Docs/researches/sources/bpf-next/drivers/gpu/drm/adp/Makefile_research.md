# Research: sources/bpf-next/drivers/gpu/drm/adp/Makefile

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/drm/adp/Makefile`
Builds two objects under one config: `adpdrm.o` from `adp_drv.o` and `adpdrm-mipi.o` from `adp-mipi.o`, both enabled by `CONFIG_DRM_ADP`. Integration role is splitting the display-pipe DRM master and its MIPI DSI host/bridge into separate modules/objects. Risk is mostly packaging/linkage awareness: the feature is not a single translation unit. Study note: when tracing probe/bind order, treat `adp_drv.c` and `adp-mipi.c` as peers.
