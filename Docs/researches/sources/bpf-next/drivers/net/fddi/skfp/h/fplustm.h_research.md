# Research: sources/bpf-next/drivers/net/fddi/skfp/h/fplustm.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/fplustm.h`
- Purpose/integration: data structures and constants for FORMAC+ tag-mode operation: descriptor layouts, queue control blocks, FIFO geometry, multicast bookkeeping, and byte-swap helpers.
- Important symbols/deps: `struct s_smt_fp_txd`/`rxd`, `struct s_smt_tx_queue`/`rx_queue`, `struct s_smt_fifo_conf`, FIFO offsets/sizes (`RBC_MEM_SIZE`, `TX_*_FIFO`, `RX_*_FIFO`), and `struct s_smt_fp` embedded in `smc->hw`.
- Risks/study notes: descriptor structs must match hardware DMA ABI and OS-specific tails from `osdef1st.h`; queue indices (`QUEUE_S`, `QUEUE_A0`, `QUEUE_R1`, `QUEUE_R2`) are hardcoded across modules; endian-reversal macros are part of the descriptor contract, not optional formatting.
