# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac5.h

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac5.h`
- Header for DWMAC5 extras: safety/ECC/parity/FSM/PPS/RX-parser register offsets and masks, VLAN-fail queue routing bits, and function prototypes for `dwmac5.c`.
- Integration role is additive rather than standalone: these definitions extend `dwmac4.h` semantics for 5.x-capable ops tables. Study note: `GMAC_RXQ_CTRL4` and `GMAC_INT_FPE_EN` are the visible signs that some queue/filter behaviors differ materially from pure DWMAC4.
