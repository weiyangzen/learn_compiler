# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/mac.c

Source group: `group-002763-f1b1fb13675c`
Grouped report: `Docs/researches/groups/group-002763-f1b1fb13675c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/mac.c`
Purpose: hardware MAC/QCU/DCU control layer. It programs TX queues, interrupt masks, RX/TX DMA stop/start behavior, descriptor parsing, and low-level receive abort / beacon queue setup.

Important symbols/configuration:
- TX queue primitives: `ath9k_hw_setuptxqueue()`, `ath9k_hw_set_txq_props()`, `ath9k_hw_resettxqueue()`, `ath9k_hw_releasetxqueue()`.
- DMA control: `ath9k_hw_txstart()`, `ath9k_hw_numtxpending()`, `ath9k_hw_abort_tx_dma()`, `ath9k_hw_stop_dma_queue()`, `ath9k_hw_stopdmarecv()`.
- RX descriptor decode: `ath9k_hw_rxprocdesc()`.
- Interrupt control: `ath9k_hw_intrpend()`, `ath9k_hw_set_interrupts()`, `ath9k_hw_enable_interrupts()`, `ath9k_hw_disable_interrupts()`, `ath9k_hw_resume_interrupts()`.
- Misc helpers: `ath9k_hw_updatetxtriglevel()`, `ath9k_hw_setrxabort()`, `ath9k_hw_beaconq_setup()`, `ath9k_hw_set_tx_filter()`.

Dependencies:
- Register/macro layer from `hw.h`, `hw-ops.h`, and definitions in `mac.h`.
- Chip revision predicates `AR_SREV_*`.
- Interrupt state in `struct ath_hw` (`imask`, `intr_ref_cnt`, MSI-related fields, tx interrupt masks).

Integration role:
- Supplies the exported HAL-like operations that higher ath9k layers call during start/stop/reset/queue configuration.
- `ath9k_hw_rxprocdesc()` is the main ABI boundary from hardware descriptor format into driver RX status.
- Interrupt-mask construction reflects runtime features like EDMA, autosleep, BB watchdog, MCI, TX/RX mitigation.

Risks:
- Register programming is very revision-sensitive; branches on `AR_SREV_*` are behavioral, not cosmetic.
- Interrupt refcounting is nontrivial: `intr_ref_cnt` semantics depend on caller pairing `disable`, `enable`, and `resume`.
- `ath9k_hw_rxprocdesc()` treats some error bits as mutually exclusive and flags “corrupt descriptor” heuristically; mistakes here can drop good frames or pass bad ones.

Study notes:
- Pair this with `mac.h` for bitfields and with `main.c`/`recv.c` for caller context.
- Queue subtype-to-QCU mapping in `ath9k_hw_setuptxqueue()` is part of the effective hardware contract.
- MSI enablement in `__ath9k_hw_enable_interrupts()` matters only after PCI probe sets `ah->msi_enabled`.
