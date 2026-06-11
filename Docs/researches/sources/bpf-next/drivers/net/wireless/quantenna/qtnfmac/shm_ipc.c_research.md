# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/shm_ipc.c

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/shm_ipc.c`
- Purpose: shared-memory IPC transport implementation with interrupt-driven RX and completion-based TX ACK handling.
- Important symbols: `qtnf_shm_ipc_init`, `qtnf_shm_ipc_send`, inbound/outbound IRQ handlers, `qtnf_shm_handle_new_data`, `waiting_for_ack`, `tx_completion`.
- Dependencies: MMIO accessors, workqueues, completions, memory barriers, and region layout from `shm_ipc_defs.h`.
- Integration role: moves raw control/data blobs over a fixed shared-memory window; RX invokes a callback, TX waits for peer ACK with timeout.
- Risks: single outstanding TX only, tracked by one `waiting_for_ack` bit/completion. RX work loops until flags clear, so a stuck peer could keep the worker hot. Timeout path clears local wait state but cannot recover peer state. Correctness depends on barrier ordering around `memcpy_toio`, `dma_wmb`, `wmb`, and flag writes.
- Study notes: the transport is minimal: write length/data, publish `NEW_DATA`, peer writes `ACK`; inbound side reads, calls callback, writes `ACK`, then raises the opposite interrupt callback.
