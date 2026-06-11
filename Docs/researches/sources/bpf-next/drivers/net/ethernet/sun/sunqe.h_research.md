# Research: sources/bpf-next/drivers/net/ethernet/sun/sunqe.h

Source group: `group-002662-d4a599285c78`
Grouped report: `Docs/researches/groups/group-002662-d4a599285c78_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/sunqe.h`
- Hardware/driver definition header for Sun QuadEthernet: QEC global registers, per-channel control/status, AMD MACE register map, descriptor formats, DMA buffer layout, and state structs `sunqec`/`sunqe`.
- Important symbols: `GLOB_*` controller config/partitioning, `CREG_*` per-channel control and error bits, `MREGS_*` MACE programming interface, descriptor flags `RXD_*`/`TXD_*`, and ring/buffer structures `qe_init_block` and `sunqe_buffers`.
- Integration role: compile-time contract for `sunqe.c`; it defines the coherent descriptor block, in-memory packet buffers, and channel/controller state the driver fills in.
- Notable configuration: packet buffers are fixed-size (`PKT_BUF_SZ`/`RXD_PKT_SZ` 1664), TX and RX logical ring sizes are 16, but descriptor arrays reserve 256 entries.
- Risks/study notes: `NEXT_RX/NEXT_TX` wrap with `*_RING_MAXSIZE` rather than `*_RING_SIZE`, which matches the inconsistency visible in `sunqe.c`; `TX_BUFFS_AVAIL()` uses `TX_RING_SIZE`, so ring accounting deserves extra scrutiny.
