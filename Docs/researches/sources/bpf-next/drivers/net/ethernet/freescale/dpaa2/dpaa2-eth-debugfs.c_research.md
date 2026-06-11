# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-debugfs.c

Source group: `group-002449-d47895d9322a`
Grouped report: `Docs/researches/groups/group-002449-d47895d9322a_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-debugfs.c`
Purpose: debugfs observability for DPAA2 Ethernet. Important symbols: global root `dpaa2_dbg_root`, per-interface add/remove helpers, and seq-file views for per-CPU stats, FQ stats, channel stats, and buffer-pool usage. Dependencies/integration: reads `dpaa2_eth_priv` internals, `dpaa2_io_query_fq_count()`, `dpaa2_io_query_bp_count()`, per-CPU stat blocks, and Management Complex object IDs for naming directories. Risks: diagnostic only, but calculations like `div64_u64(ch->stats.frames, ch->stats.cdan)` can be sensitive if `cdan` is zero unless guarded elsewhere. Study notes: this file is useful for understanding runtime queue/channel topology without touching the main datapath.
