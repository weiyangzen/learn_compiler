# Research: sources/bpf-next/drivers/firmware/tegra/ivc.c

Source group: `group-001299-53f6e41f693c`
Grouped report: `Docs/researches/groups/group-001299-53f6e41f693c_research.md`

## `sources/bpf-next/drivers/firmware/tegra/ivc.c`
- Purpose: generic Tegra IVC queue implementation with frame-based shared-memory transport, DMA synchronization hooks, and a three-state reset handshake (`ESTABLISHED`, `SYNC`, `ACK`).
- Important symbols: cacheline-aligned `struct tegra_ivc_header` splits TX-owned and RX-owned state; `tegra_ivc_read_get_next_frame()`/`tegra_ivc_read_advance()` and `tegra_ivc_write_get_next_frame()`/`tegra_ivc_write_advance()` implement queue operations; `tegra_ivc_notified()` runs the reset state machine; `tegra_ivc_init()` validates alignment, non-overlap, frame sizing, and optional DMA mapping.
- Dependencies/integration: used by the Tegra186-class BPMP backend; relies on `iosys_map`, DMA APIs, and explicit memory barriers for correctness across potentially non-coherent peers.
- Risks/study notes: the code treats over-full queues as empty/full-safe conditions to harden against malformed peers; callers that pass `peer == NULL` skip DMA mapping/sync and must provide already-valid physical addresses and coherence behavior themselves; reset completion is not instantaneous and surfaces as `-EAGAIN` until both endpoints converge.
