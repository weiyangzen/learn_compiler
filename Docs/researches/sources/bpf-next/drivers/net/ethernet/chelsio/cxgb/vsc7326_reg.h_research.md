# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/vsc7326_reg.h

Source group: `group-002429-712b212ba959`
Grouped report: `Docs/researches/groups/group-002429-712b212ba959_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/vsc7326_reg.h`
- Purpose: register map and statistic IDs for the VSC7321/VSC7326 MAC family.
- Important symbols/configuration: `CRA(blk, sub, adr)` encodes the device’s composite register addressing scheme; the file defines system, BIST, FIFO, SPI4, 10GbE/tri-speed MAC, MII management, ingress filtering, and RMON statistic register IDs.
- Dependencies: none beyond consumers using these macros.
- Integration role: ABI header backing `vsc7326.c`; especially important for table-driven initialization and indirect register access.
- Risks: comments mention VSC7321 while the driver file targets VSC7326; the file explicitly says not all registers are used, so consumers must separate authoritative hardware layout from actual driver support.
- Study notes: the statistics enum values map directly into `CRA(0x4, pn, reg)` addressing, which explains the compact `port_stats_update()` implementation.
