# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4.h

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4.h`
- Main register/mask header for DWMAC4/5 EQoS-class cores: MAC config/filter/queue routing, MTL queue control, interrupt bits, HW feature registers, L3/L4 filters, timestamp status, and address helper functions parameterized by optional `dwmac4_addrs`.
- Integration role is foundational for `dwmac4_core.c`, `dwmac4_dma.c`, `dwmac4_lib.c`, and `dwmac5.c`. Study note: the address helper indirection is important because some platforms relocate MAC/MTL/DMA sub-blocks without changing higher-level logic.
