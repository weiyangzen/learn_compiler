# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/ce.h

Source group: `group-002738-15c2b21ce464`
Grouped report: `Docs/researches/groups/group-002738-15c2b21ce464_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/ce.h`
- Purpose: CE constants, shared pipe/ring structures, and CE public API declarations.
- Important symbols/config:
  - Flags: `CE_ATTR_BYTE_SWAP_DATA`, `CE_ATTR_DIS_INTR`.
  - Ring helpers: `CE_RING_IDX_INCR`, `CE_DESC_RING_ALIGN`, `ATH12K_CE_RX_POST_RETRY_JIFFIES`.
  - Shared FW-facing config structs: `service_to_pipe`, `ce_pipe_config`.
  - Host-only metadata: `ce_attr`, `ath12k_ce_ring`, `ath12k_ce_pipe`, `ath12k_ce`.
- Dependencies:
  - Uses kernel DMA/SKB/spinlock/work/timer types through included headers elsewhere.
  - `ath12k_ce_pipe.recv_cb` couples CE RX completions to upper-layer packet handlers.
- Integration role: defines the ABI between CE implementation and the rest of ath12k; also includes structures explicitly shared with firmware/QMI startup messaging.
- Risks:
  - `ce_pipe_config` and related shared structs are firmware-facing, so layout/endian stability matters.
  - `ath12k_ce_ring.skb[]` is a flexible array carrying host ownership state parallel to HW ring entries.
- Study notes:
  - `nentries_mask` assumes power-of-two ring sizing.
  - `ath12k_ce.ce_lock` protects all CE pipe rings globally, not per-pipe.
