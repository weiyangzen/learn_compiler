# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_txrx.h

Source group: `group-002490-6dcb4a787972`
Grouped report: `Docs/researches/groups/group-002490-6dcb4a787972_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_txrx.h`
- Purpose: datapath contract header defining ring/buffer/stat structures, Tx/Rx sizing constants, interrupt-throttle settings, and small inline helpers used by the Tx/Rx implementation.
- Important symbols/configuration: `struct i40e_ring` is the key queue object, with descriptor memory, DMA state, XDP state, four cursor indices, stats, and feature flags; `struct i40e_tx_buffer` and `struct i40e_rx_buffer` are the software shadows for DMA ownership; `I40E_ITR_*`, `I40E_ITR_DYNAMIC`, and `I40E_ITR_ADAPTIVE_*` encode the driver’s interrupt moderation model; `I40E_MAX_BUFFER_TXD`, `I40E_MAX_DATA_PER_TXD`, `DESC_NEEDED`, and `i40e_txd_use_count()` capture hardware Tx descriptor limits.
- Dependencies: imports `libie` PCTYPE constants for RSS defaults, XDP types, and descriptor/layout definitions from `i40e_type.h`.
- Integration role: shared ABI between the implementation file and the rest of the driver. Other code can allocate rings, choose queue behavior, and inspect/update queue state without re-encoding descriptor math.
- Risks: `i40e_get_head()` assumes the Tx head writeback lives immediately after `count` descriptors, matching the extra `u32` reserved in Tx ring allocation; breaking that layout corrupts queue accounting. `i40e_chk_linearize()` is critical because hardware can only source eight data buffers per packet; misunderstanding its GSO-specific path can create silent transmit failures.
- Study notes: `itr_setting` stores user-facing microsecond values plus a dynamic flag, not raw register contents. `next_to_process` is specifically for in-progress Rx packet assembly, while `next_to_clean` only advances on EOP. `ring_uses_build_skb()` gates the newer zero-copy-ish receive path; fallback behavior is tied to buffer sizing and page geometry.
