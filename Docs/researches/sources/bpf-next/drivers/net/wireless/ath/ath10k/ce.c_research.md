# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/ce.c

Source group: `group-002720-f1828efbb471`
Grouped report: `Docs/researches/groups/group-002720-f1828efbb471_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/ce.c`
- Purpose: low-level Copy Engine implementation for ath10k’s host-target transport rings, covering ring programming, DMA descriptor management, completion handling, interrupt control, and ring allocation/free.
- Important symbols/config: helpers abstract register accesses and CE-specific fields; major operations are `ath10k_ce_send*`, `ath10k_ce_rx_post_buf`, completion walkers for recv/send, revoke/cancel helpers, per-engine interrupt service, ring init/deinit, pipe alloc/free, and optional RRI DDR support. There are separate ops tables for 32-bit descriptors and WCN3990-style 64-bit descriptors.
- Dependencies/integration: depends on `ce.h` interfaces/types, HIF/core hardware descriptions (`ar->hw_ce_regs`, `ar->hw_params`, `ar->regs`), and bus ops supplied by PCI/AHB/SNOC frontends. This is the transport substrate under BMI/HTC/HTT.
- ABI/binary-facing details: descriptor formats and register layouts are hardware ABI. Rings must be power-of-two sized and aligned to `CE_DESC_RING_ALIGN`. Shadow write-index registers and DDR-based read-index reporting are optional hardware features selected from runtime `hw_params`.
- Risks: ring arithmetic and locking are delicate; several paths special-case CE5 or disabled interrupts. Some free paths use fixed `sizeof(struct ce_desc)` or `sizeof(struct ce_desc_64)` assumptions, so mismatching alloc/free ops would be severe. The code relies on cached hardware indices for performance; stale index handling is intentional and subtle.
- Study notes: start with the ring invariants in `struct ath10k_ce_ring`, then trace send path, receive-post/completion path, interrupt service, and finally pipe allocation plus 32-bit vs 64-bit ops split.
