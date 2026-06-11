# Research: sources/bpf-next/drivers/infiniband/sw/rxe/Kconfig

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/Kconfig`
- Purpose: build-time configuration for the software RoCE driver.
- Important symbols/config: `CONFIG_RDMA_RXE` is a tristate, requires `INET`, `PCI`, `INFINIBAND`, `64BIT`, and `INFINIBAND_VIRT_DMA`; selects `NET_UDP_TUNNEL` and `CRC32`.
- Dependencies: docs reference rdma-core userspace support (`librxe`) and the RXE wiki.
- Integration role: gates compilation of the entire `drivers/infiniband/sw/rxe` subtree.
- Risks: explicit `64BIT` dependency matters because ABI version comments in `rxe.h` mention 32-bit layout differences.
- Study notes: the dependencies explain why RXE relies on software DMA and UDP/IP infrastructure.
