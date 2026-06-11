# Research: sources/bpf-next/drivers/media/platform/xilinx/xilinx-vipp.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-vipp.c`
- Purpose: composite driver that owns the Xilinx media device/V4L2 device, discovers graph-connected subdevices and DMA endpoints from DT, registers async notifiers, and materializes media links.
- Important symbols/deps: `struct xvip_graph_entity`, graph parse/build helpers (`xvip_graph_parse_one`, `xvip_graph_build_one`, `xvip_graph_build_dma`), notifier callbacks, DMA init via `xvip_dma_init()`, V4L2/media device init/cleanup. Depends heavily on OF graph, `v4l2_fwnode_parse_link()`, and `xilinx-dma.h`.
- Integration/risk/study notes: this is the graph orchestrator tying subdev IP blocks and DMA nodes into a usable media topology. Risks are mostly DT consistency errors: invalid port numbers, missing remote entities, missing `ports` node, or empty subdev graph all abort bring-up.
