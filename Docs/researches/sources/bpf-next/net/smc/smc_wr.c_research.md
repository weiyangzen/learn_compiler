# Research: sources/bpf-next/net/smc/smc_wr.c

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/smc/smc_wr.c`
- Purpose: low-level RDMA work-request engine for SMC control traffic and RDMA writes. It manages TX/RX CQ processing, pending-send bookkeeping, DMA mappings, and per-link WR memory.
- Important symbols/dependencies: TX path helpers `smc_wr_tx_get_free_slot()`, `smc_wr_tx_send[_wait]()`, `smc_wr_reg_send()`, CQ handlers/tasklets, and RX registration/demux via `smc_wr_rx_register_handler()` plus `smc_wr_rx_demultiplex()`. It depends on IB verbs, per-link arrays/buffers, tasklets, percpu refs, and link teardown (`smcr_link_down_cond_sched()`).
- Integration/risk/study notes: pending TX lookup is a linear scan by `wr_id`, with a separate special case for the v2 large-buffer slot. RX demux assumes the handler hash is fully populated before traffic starts and then remains immutable. Allocation/free and CQ-drain paths are tightly coupled to link lifetime; timeout paths intentionally force link-down to recover from stuck hardware queues.
