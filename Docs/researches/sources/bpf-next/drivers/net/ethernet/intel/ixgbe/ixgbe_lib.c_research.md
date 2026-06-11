# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_lib.c

Source group: `group-002521-f5c15a2af1e1`
Grouped report: `Docs/researches/groups/group-002521-f5c15a2af1e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_lib.c`
- Purpose: core queue/ring/vector allocation logic for ixgbe, including feature-combination queue sizing, ring-to-register mapping, interrupt capability setup, and q_vector/ring object lifecycle.
- Important symbols/configuration:
  - RSS masks: `IXGBE_RSS_{64Q,16Q,8Q,4Q,2Q}_MASK`, `IXGBE_RSS_DISABLED_MASK`.
  - Queue planning follows a strict precedence: DCB+SR-IOV, DCB, SR-IOV, then plain RSS.
  - `ixgbe_xdp_queues()` caps XDP queues at `min(IXGBE_MAX_XDP_QS, nr_cpu_ids)` and requires `adapter->xdp_prog`.
- Queue-count selection:
  - `ixgbe_set_num_queues()` initializes a one-queue baseline, then escalates based on enabled features.
  - `ixgbe_set_{dcb_sriov,dcb,sriov,rss}_queues()` compute queue counts, ring feature indices/masks, pool counts, and netdev TC mappings.
  - FCoE is integrated conditionally under `#ifdef IXGBE_FCOE`, sometimes as dedicated queues and sometimes merged/shared with RSS/DCB queues.
- Ring/register mapping:
  - `ixgbe_cache_ring_register()` mirrors the same precedence order to assign `reg_idx` and ring metadata after queues are allocated.
  - `ixgbe_cache_ring_{dcb_sriov,dcb,sriov,rss}()` assign Rx/Tx rings to hardware queue register indices.
  - `ixgbe_get_first_reg_idx()` encodes MAC-generation-specific queue numbering for DCB traffic classes.
- Interrupt capability:
  - `ixgbe_set_interrupt_capability()` prefers MSI-X via `ixgbe_acquire_msix_vectors()`, then degrades to MSI/legacy by disabling features that depend on many vectors: DCB, SR-IOV, RSS scaling.
  - `ixgbe_reset_interrupt_capability()` tears down MSI-X or MSI state.
  - `ixgbe_init_interrupt_scheme()` ties everything together: compute queues, choose interrupt mode, allocate q_vectors, map rings, log configuration, and mark adapter down during setup.
- q_vector/ring allocation:
  - `ixgbe_alloc_q_vector()` allocates one vector plus embedded ring structs, attaches NAPI, sets NUMA/CPU affinity, initializes per-ring defaults, and installs rings into adapter arrays.
  - `ixgbe_alloc_q_vectors()` distributes Tx/XDP/Rx rings across available vectors, with a special Rx-only allocation path when vectors are abundant.
  - `ixgbe_free_q_vector()` and `ixgbe_free_q_vectors()` remove adapter pointers, delete NAPI, and free via RCU because stats paths may still observe rings.
  - `ixgbe_add_ring()` builds q_vector Tx/Rx ring linked lists and seeds `next_update`.
- Other visible integration point:
  - `ixgbe_tx_ctxtdesc()` emits an advanced Tx context descriptor, setting `DExt` and context descriptor type bits before storing descriptor fields.
- Dependencies:
  - PCI/MSI/MSI-X kernel APIs, NAPI, NUMA/CPU topology helpers, netdev TC helpers, XDP ring markers, and ixgbe feature/ring structures/macros from `ixgbe.h`.
  - Optional compile-time features: `CONFIG_IXGBE_DCB`, `IXGBE_FCOE`, `CONFIG_IXGBE_DCA`.
- Risks:
  - Feature fallback is destructive: failing MSI-X reconfigures the adapter by disabling DCB, SR-IOV, and scaling features, so call ordering matters.
  - Queue-count and register-mapping code must stay aligned; any divergence would misprogram rings even if counts look correct.
  - FCoE paths are heavily conditional and branch on offsets/indices; shared-vs-dedicated queue behavior needs careful tracing when debugging.
  - q_vector allocation interleaves rings across vectors using `v_count`; mistakes in index arithmetic would be subtle and topology-dependent.
- Study notes:
  - This file is the central place for “how many queues/vectors exist” and “which hardware queue each software ring uses”.
  - `adapter->ring_feature[...]` is the main state carrier between allocation and mapping phases.
  - MSI-X count is capped both by CPU count and hardware vector limits, then reduced by `NON_Q_VECTORS` before q_vector assignment.
