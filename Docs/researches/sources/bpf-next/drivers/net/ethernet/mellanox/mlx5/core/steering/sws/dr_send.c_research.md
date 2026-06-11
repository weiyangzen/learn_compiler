# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_send.c

Source group: `group-002574-c6570241bf17`
Grouped report: `Docs/researches/groups/group-002574-c6570241bf17_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_send.c`
**Purpose.** Provides low-level transport for programming steering ICM and modify-header arguments through an RC QP/CQ send ring, plus a pooled allocator for `mlx5dr_ste_send_info`.

**Important symbols/configuration.** `QUEUE_SIZE`, `SIGNAL_PER_DIV_QUEUE`, `TH_NUMS_TO_DRAIN`, and `DR_SEND_INFO_POOL_SIZE` size the send queue and batching behavior. `struct postsend_info` abstracts two send types: `WRITE_ICM` and `GTA_ARG`. `dr_rdma_segments()` builds WQEs for RDMA write/read or flow-table access opcodes. `dr_postsend_icm_data()` serializes posting under `send_ring->lock`, manages CQ draining, and tracks signaled completions. Public entry points include `mlx5dr_send_postsend_ste()`, `_htbl()`, `_formatted_htbl()`, `_action()`, `_pattern()`, and `_args()`.

**Dependencies.** Tied directly to mlx5 core/IB internals: QP/CQ creation, DMA registration, mkeys, WQE/CQE formats, UAR doorbells, and driver command interfaces. Also used by rule, matcher, STE, and pattern code.

**Integration role.** This is the hardware programming backend for the steering subsystem. Higher layers prepare STE/action bytes; this file gets them into device memory and ensures visibility/ordering.

**Risks.** Hardware error handling is shallow: an errored CQ/QP flips `err_state` and later posts are skipped. Pending-WQE accounting is subtle because `WRITE_ICM` consumes both write and read operations. Memory-copy fallback for large inline payloads depends on ring buffer indexing and MR setup. Many functions assume device-specific queue semantics and exact structure layouts.

**Study notes.** The paired RDMA write + read for `WRITE_ICM` is the synchronization mechanism worth tracing first. Also note the distinction between writing reduced STE data versus full formatted tables.
