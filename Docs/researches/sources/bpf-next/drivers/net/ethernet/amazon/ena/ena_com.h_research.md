# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_com.h

Source group: `group-002384-a3ecf44b51a7`
Grouped report: `Docs/researches/groups/group-002384-a3ecf44b51a7_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_com.h`
- Purpose: public interface and core data model for the ENA communication layer.
- Important symbols: `struct ena_com_dev`, `struct ena_com_admin_queue`, `struct ena_com_io_sq/cq`, `struct ena_rss`, `struct ena_com_phc_info`, `struct ena_com_dev_get_features_ctx`, and the exported API prototypes for admin, IO, RSS, PHC, stats, and interrupt moderation.
- Dependencies: ENA ABI headers (`ena_common_defs.h`, `ena_admin_defs.h`, `ena_eth_io_defs.h`, `ena_regs_defs.h`) plus standard Linux DMA/MMIO/netdevice infrastructure.
- Integration role: shared contract between `ena_com.c`, `ena_eth_com.c`, and upper driver layers such as `ena_netdev.c`.
- Risks: many inline helpers assume queue sizes are powers of two and that callers have already validated indices; `struct ena_com_dev` is large and central, so initialization ordering matters a lot.
- Study notes: this header is the best map of subsystem responsibilities. The division between admin queue control (`ena_com_*`) and fast-path descriptor preparation (`ena_eth_com_*`) is explicit.
