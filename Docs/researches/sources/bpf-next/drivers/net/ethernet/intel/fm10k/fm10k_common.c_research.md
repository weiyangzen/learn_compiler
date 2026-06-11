# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_common.c

Source group: `group-002483-4dcf9f3d49f1`
Grouped report: `Docs/researches/groups/group-002483-4dcf9f3d49f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_common.c`
- Purpose: generic low-level fm10k hardware helpers for PCIe capability discovery, queue shutdown, stats accumulation, invariant initialization, and host-state detection.
- Important symbols: `fm10k_get_bus_info_generic`, `fm10k_get_invariants_generic`, `fm10k_start_hw_generic`, `fm10k_disable_queues_generic`, `fm10k_stop_hw_generic`, `fm10k_update_hw_stats_q`, `fm10k_get_host_state_generic`.
- Dependencies: PCI config readers (`fm10k_read_pci_cfg_word`), MMIO accessors, register constants such as `FM10K_TXDCTL`, `FM10K_RXQCTL`, queue stats registers, mailbox ops, and hardware struct subobjects like `hw->mac`, `hw->mbx`, and stats records.
- Integration role: provides reusable implementations likely installed into hardware-op tables for both PF and VF variants where behavior is common.
- Stats model: reads 32-bit and 48-bit counters as deltas relative to software-maintained bases, then conditionally accumulates into queue-visible counts only if queue ownership IDs stayed stable during sampling.
- Risks: queue-disable and stats-update loops are race-sensitive around live hardware ownership changes; the code mitigates this with repeated owner-ID reads and timeout-based polling, but stale/removed devices remain a special case handled via `FM10K_REMOVED`.
- Another risk: `fm10k_get_host_state_generic` treats mailbox timeout, lost Tx-enable, and missing logical-port map as link-readiness faults, so it couples control-plane health directly to reported host readiness.
- Study notes: the queue stats update logic is a good example of defensive sampling against reassignable hardware queues.
