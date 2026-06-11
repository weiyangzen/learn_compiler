# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_txrx_common.h

Source group: `group-002490-6dcb4a787972`
Grouped report: `Docs/researches/groups/group-002490-6dcb4a787972_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_txrx_common.h`
- Purpose: small shared Tx/Rx helper header for code paths that need common descriptor-building, stats, XDP result encoding, programming-status detection, and writeback arming.
- Important symbols/configuration: `I40E_XDP_PASS`, `I40E_XDP_CONSUMED`, `I40E_XDP_TX`, `I40E_XDP_REDIR`, `I40E_XDP_EXIT` define the internal XDP action bitmask contract; `build_ctob()` packs a data descriptor qword; `i40e_update_tx_stats()` and `i40e_update_rx_stats()` update both per-ring and per-vector counters; `WB_STRIDE` and `i40e_arm_wb()` implement the “write back on ITR” heuristic.
- Dependencies: pulls in full driver context from `i40e.h` and relies on descriptor bit definitions from `i40e_type.h` through that include chain.
- Integration role: centralizes primitives reused by normal and AF_XDP/zero-copy receive-transmit paths so they share descriptor encoding and status semantics.
- Risks: `i40e_rx_is_programming_status()` intentionally reuses the SPH bit as a programming-status marker because packet split is unsupported here; if packet-split support were added without revisiting this invariant, status descriptors and real packets could be misclassified.
- Study notes: `i40e_arm_wb()` is not a generic “interrupt me later” flag; it is narrowly tied to X722-style WB-on-ITR behavior and only triggers when there are pending descriptors below the `WB_STRIDE` threshold.
