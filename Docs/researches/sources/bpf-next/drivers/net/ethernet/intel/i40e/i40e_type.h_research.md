# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_type.h

Source group: `group-002490-6dcb4a787972`
Grouped report: `Docs/researches/groups/group-002490-6dcb4a787972_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_type.h`
- Purpose: low-level hardware/firmware definition header. For this subset, its most important role is defining descriptor layouts, queue math, and bitfield encodings consumed directly by `i40e_txrx.c`.
- Important symbols/configuration: `I40E_DESC_UNUSED()` is the ring free-space primitive; `union i40e_16byte_rx_desc`, `union i40e_32byte_rx_desc`, `struct i40e_tx_desc`, `struct i40e_tx_context_desc`, and `struct i40e_filter_program_desc` define the on-ring ABI; the `I40E_RXD_*`, `I40E_TX_DESC_*`, `I40E_TXD_CTX_*`, and `I40E_TXD_FLTR_*` masks/shifts are the descriptor field encodings; `struct i40e_hw` exposes link speed, capabilities, debug mask, and PF identity used by adaptive ITR, RSS, and Flow Director logic.
- Dependencies: includes admin queue and HMC headers plus UAPI Ethernet definitions; higher-level driver headers build queue/VSI logic on top of these hardware-facing types.
- Integration role: this is the binary contract with the NIC and firmware. All Tx/Rx programming, filter setup, interrupt control writes, and queue accounting in the implementation file depend on these exact layouts and bit positions.
- Risks: bitfield misuse here becomes wire-visible hardware misprogramming. The header also contains duplicate definitions of `I40E_TXD_FLTR_QW1_ATR_SHIFT`/`MASK`, which is harmless if identical but easy to overlook during maintenance. `I40E_DESC_UNUSED()` wraparound arithmetic is small but foundational; any change alters queue stop/wake safety everywhere.
- Study notes: descriptor writeback fields multiplex meanings depending on descriptor type, especially Rx programming-status descriptors versus packet descriptors. The context descriptor `DTYPE` shares the same value as NOP, so meaning comes from how the queue consumes it, not from a distinct type code alone.
