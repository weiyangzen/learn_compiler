# Research: sources/bpf-next/include/linux/platform_data/edma.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/edma.h`
- TI EDMA platform header describing controller/channel/slot concepts and board-specific mapping data.
- Important symbols: `enum dma_event_q`, channel/slot packing macros (`EDMA_CTLR_CHAN`, `EDMA_FILTER_PARAM`), `struct edma_rsv_info`, and `struct edma_soc_info` with queue defaults, reserved resources, memcpy channels, xbar mapping, and slave map.
- Dependency is a forward-declared `struct dma_slave_map`.
- Integration role: used by EDMA controller/clients to represent SoC event routing and static reservation policy that generic DMAEngine APIs do not encode.
- Risks/study notes: channel IDs encode controller and channel in one integer, so callers must use the helper macros consistently. Reservation arrays are raw `[start,end]` pairs with no extra typing.
