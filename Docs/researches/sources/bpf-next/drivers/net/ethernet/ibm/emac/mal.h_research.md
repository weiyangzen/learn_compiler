# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/mal.h

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/mal.h`
Purpose: declares MAL register definitions, descriptor format, client interface, instance state, and helper APIs.

- Important symbols: `struct mal_descriptor`, `struct mal_commac_ops`, `struct mal_commac`, `struct mal_instance`, DCR register macros (`MAL_CFG`, `MAL_ESR`, `MAL_TX*`, `MAL_RX*`), descriptor bits (`MAL_RX_CTRL_*`, `MAL_TX_CTRL_*`), and helpers like `mal_rx_size`, `mal_tx_chunks`, `MAL_CHAN_MASK`.
- Configuration: feature flags `MAL_FTR_CLEAR_ICINTSTAT` and `MAL_FTR_COMMON_ERR_INT` are Kconfig-gated; max TX/RX size is fixed at 4080 bytes.
- Dependencies: used directly by `core.c` and implemented by `mal.c`. It also exports ethtool register dump structures.
- Integration role: defines the contract between EMAC commac users and the shared MAL engine, including callback entry points and flag bits like `MAL_COMMAC_RX_STOPPED` / `MAL_COMMAC_POLL_DISABLED`.
- Risks: descriptor sizes and channel-offset calculations are central to DMA ring correctness. The comment about “MAL version” not matching IBM terminology matters when comparing against external docs.
- Study notes: if analyzing datapath layout, start with `mal_descriptor`, `mal_tx_bd_offset`, and `mal_rx_bd_offset`; those explain how one coherent BD allocation is partitioned across all channels.
