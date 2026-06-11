# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_xdp.h

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_xdp.h`
- Purpose: XDP-facing public declarations for the stmmac driver.
- Important symbols: `STMMAC_RX_DMA_ATTR` encodes DMA mapping attributes used for AF_XDP buffers; function prototypes expose pool setup and program install entry points.
- Dependencies: relies on shared `stmmac` types via includers rather than including them directly.
- Integration role: thin interface layer used by the main driver and XDP setup paths.
- Study note: the DMA attribute choice (`SKIP_CPU_SYNC | WEAK_ORDERING`) is important for zero-copy performance and correctness expectations.
