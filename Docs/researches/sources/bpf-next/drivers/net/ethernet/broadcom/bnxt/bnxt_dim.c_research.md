# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_dim.c

Source group: `group-002413-745d889e93ca`
Grouped report: `Docs/researches/groups/group-002413-745d889e93ca_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_dim.c`
- Purpose: DIM workqueue callback that applies adaptive RX interrupt moderation to a completion ring.
- Important symbols/configuration: `bnxt_dim_work()` locates `struct dim`, parent `bnxt_cp_ring_info`, and owning `bnxt_napi`; obtains `net_dim_get_rx_moderation(dim->mode, dim->profile_ix)`; writes `usec`/`pkts` into `cpr->rx_ring_coal`; pushes settings via `bnxt_hwrm_set_ring_coal()`; resets DIM state to `DIM_START_MEASURE`.
- Dependencies: Linux DIM library and the BNXT completion-ring/NAPI embedding layout declared in `bnxt.h`.
- Integration role: this is the active bridge from DIM’s generic tuning engine to BNXT firmware ring-coalescing configuration.
- Risks: no explicit error handling from `bnxt_hwrm_set_ring_coal()`, so failed HWRM updates leave DIM state advanced anyway. The container-of chain assumes `dim` is always the `cp_ring.dim` member.
- Study notes: together with `bnxt_debugfs.c`, this file shows the full DIM loop: observe state in debugfs, and apply new moderation here.
