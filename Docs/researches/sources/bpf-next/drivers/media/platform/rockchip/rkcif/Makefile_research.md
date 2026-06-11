# Research: sources/bpf-next/drivers/media/platform/rockchip/rkcif/Makefile

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/Makefile`
Build file for `rockchip-cif.o`, split into DVP capture, MIPI capture, device, interface, and stream objects. Even without the child sources here, this manifest makes the internal layering visible: transport-specific capture frontends feed shared device/interface/stream code.
