# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/dma.c

Source group: `group-002747-9acc4111092e`
Grouped report: `Docs/researches/groups/group-002747-9acc4111092e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/dma.c`
- Purpose: low-level DMA and interrupt-mask control for ath5k; it starts/stops RX/TX DMA, manages descriptor pointers, maps hardware ISR state into driver interrupt bits, and initializes/stops the DMA block.
- Important symbols: `ath5k_hw_start_rx_dma`, `ath5k_hw_stop_rx_dma`, `ath5k_hw_start_tx_dma`, `ath5k_hw_stop_tx_dma`, `ath5k_hw_{get,set}_{rxdp,txdp}`, `ath5k_hw_get_isr`, `ath5k_hw_set_imr`, `ath5k_hw_update_tx_triglevel`, `ath5k_hw_dma_{init,stop}`.
- Configuration split is hardware-generation specific: AR5210 uses `AR5K_CR`, `AR5K_BSR`, and two non-QCU TX descriptor registers; newer chips use QCU/DCU registers, per-queue enable/disable, `PISR/SISR*`, and quiet/early-termination mechanisms when queues do not drain.
- Dependencies: `ath5k.h` state (`ah_version`, `ah_txq`, `ah_imr`, queue counts, MAC revision), `reg.h` register macros/bitfields, and debug helpers. It also assumes queue setup for newer chips is handled elsewhere (`qcu.c` per comments).
- Integration role: this is the hardware-facing backend for higher TX/RX paths. Descriptor ownership, queue liveness, and interrupt delivery all pass through here before mac80211-visible work runs.
- Risks: stop paths poll with bounded waits and can return `-EBUSY`; queue stop on AR5210 has a suspicious beacon/CAB branch (`TXD1 & ~TXD1`) and an explicit “XXX Fix me”; `ath5k_hw_get_isr` relies on careful write-to-clear ordering to avoid losing interrupt causes; `ath5k_hw_update_tx_triglevel` temporarily disables global interrupts and must restore the previous mask correctly.
- Study notes: focus on the AR5210 vs QCU/DCU bifurcation, the `pisr_clear` logic that avoids clearing SISR-derived events too early, and the quiet-mechanism fallback for stuck pending frames on later MACs.
