# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9002_mac.c

Source group: `group-002754-1b4c2b66961d`
Grouped report: `Docs/researches/groups/group-002754-1b4c2b66961d_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9002_mac.c`
This file implements AR9002 MAC-layer hardware ops for RX enable, interrupt decoding, TX descriptor construction/parsing, and RX descriptor setup.

Important symbols/configuration:
- `ar9002_hw_get_isr()` is the central interrupt handler frontend. It handles:
  - async/sync interrupt cause flow for non-`AR_SREV_9100`,
  - RAC vs non-RAC register layouts,
  - beacon misc sub-interrupts via `AR_ISR_S2`,
  - TX queue status extraction into `ah->intr_txqs`,
  - generic timer interrupt decoding via `AR_ISR_S5`,
  - fatal PCI/host interface error promotion to `ATH9K_INT_FATAL`.
- `ar9002_set_txdesc()` fills `struct ar5416_desc` from `struct ath_tx_info`, including aggregation state, rate series, RTS/CTS, key index, per-rate power, and first/middle/last buffer distinctions.
- `ar9002_hw_proc_txdesc()` parses completion status, retry/failure causes, BA bitmap info, RSSI/EVM, and adapts trigger level on underruns.
- `ath9k_hw_setuprxdesc()` is exported and initializes RX descriptors with buffer length and interrupt request bits.
- `ar9002_hw_attach_mac_ops()` wires these functions into `struct ath_hw_ops`.

Dependencies and integration role:
- Strongly coupled to `hw.h` definitions: register accessors (`REG_READ/WRITE`), silicon revision predicates, descriptor layouts, bitfield helpers (`MS`, `SM`), interrupt enums, and status flags.
- Sits between higher-level ath9k queue logic and raw descriptor/register programming.

Risks:
- Interrupt ack/clear behavior differs materially between RAC and non-RAC hardware; clearing the wrong register would lose interrupts or retrigger them.
- `ar9002_set_txdesc()` relies on exact aggregation state transitions; incorrect `is_first/is_last/aggr` combinations can corrupt hardware interpretation.
- `READ_ONCE`/`WRITE_ONCE` use shows concurrent DMA visibility matters; descriptor field ordering is not arbitrary.
- `ar9002_hw_proc_txdesc()` treats underruns as tuning signals by calling `ath9k_hw_updatetxtriglevel()`, so status parsing affects runtime stability.

Study notes:
- Follow the lifecycle: fill TX desc -> hardware transmits -> parse TX status.
- Compare first-buffer and continuation-buffer paths in `ar9002_set_txdesc()`; most control fields are only valid on the first descriptor.
- `ar9002_hw_get_isr()` is a good map of chip-generation differences inside the MAC block.
