# Research: sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-interface.h

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-interface.h`
Purpose: exports the interface-subdevice registration/unregistration and input-format lookup helpers. Important symbols are `rkcif_interface_{register,unregister,find_input_fmt}`.

Dependencies/integration: used by DVP/MIPI capture backends during entity creation. Study note: this is the boundary between hardware-specific DMA code and the generic media-controller-facing interface layer.
