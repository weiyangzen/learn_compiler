# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bnad.h

Source group: `group-002421-b4a61ee73c9e`
Grouped report: `Docs/researches/groups/group-002421-b4a61ee73c9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bnad.h`
- Purpose: private Linux-driver header for `bnad.c`, debugfs, and ethtool code. It defines OS-facing control structures, queue-local unmap bookkeeping, runtime flags, and exported helper prototypes.
- Important symbols/configuration:
  - Queue limits/defaults: `BNAD_TXQ_DEPTH`, `BNAD_RXQ_DEPTH`, max queue/path counts, MTU, wake/refill thresholds.
  - `struct bnad`: top-level driver instance, combining netdev/PCI state, BNA core, timers, locks, resource arrays, queue info, stats, and debugfs state.
  - Datapath-private structures: `bnad_tx_unmap`, `bnad_rx_unmap`, `bnad_rx_unmap_q`, `bnad_rx_ctrl`, `bnad_tx_info`, `bnad_rx_info`.
  - Config/run flags: `BNAD_CF_*`, `BNAD_RF_*`; queue flag bits `BNAD_TXQ_*`, `BNAD_RXQ_*`.
  - Macros like `BNAD_FRAME_SIZE()`, `BNAD_NUM_TXQ`, `BNAD_NUM_RXP`, and `bnad_enable_rx_irq_unsafe()`.
- Dependencies:
  - Includes Linux networking/workqueue/firmware headers and `bna.h`.
  - The unmap structures assume BFI vector-count limits and BNA queue structs defined in lower layers.
- Integration role:
  - Gives Linux glue code a place to store per-queue DMA metadata and async-completion state that the BNA core intentionally does not know about.
  - Declares cross-file helpers used by debugfs and ethtool modules.
- Risks:
  - Many dimensions are fixed-size arrays keyed by compile-time maxima, while runtime counts are smaller; loops must honor runtime fields.
  - `bnad_enable_rx_irq_unsafe()` is intentionally lock/ordering-sensitive and only safe when queue state is valid.
  - `struct bnad` mixes control-plane, datapath, and debugfs fields, so lifetime ordering matters during teardown.
- Study notes:
  - Read this after `bna_types.h` to understand what is OS-private versus shared BNA core state.
  - The `*_info` and `*_unmap*` structs are the key additions that make the abstract BNA queues usable with skbs/pages.
