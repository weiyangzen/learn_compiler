# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_mac.h

Source group: `group-002756-a53b50a4ee2e`
Grouped report: `Docs/researches/groups/group-002756-a53b50a4ee2e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_mac.h`
Purpose: Descriptor-format and MAC-specific constant definitions for AR9003, plus prototypes for the MAC helper functions implemented in `ar9003_mac.c`.

Important symbols/configuration:
- Bitfield macros like `AR_DescId`, `AR_TxRxDesc`, `AR_TxQcuNum`, `AR_BufLen`, `AR_TxPtrChkSum`, and `AR_PAPRDChainMask` define the on-ring descriptor encoding used by the TX path.
- `MAP_ISR_S2_*` constants are used when expanding beacon-misc interrupt bits in ISR handling.
- Packed/aligned descriptor structs:
  - `struct ar9003_rxs`: RX status descriptor with 12 words.
  - `struct ar9003_txc`: TX control descriptor with 24 control words plus padding to 128 bytes.
  - `struct ar9003_txs`: TX status descriptor with 9 words.
- Function prototypes expose MAC attach, RX buffer programming, RX descriptor parsing, and TX status ring setup/reset.

Dependencies/integration:
- Included by `ar9003_mac.c`; also relies on shared ath9k types like `struct ath_hw`, `struct ath_rx_status`, and `enum ath9k_rx_qtype` from other headers.
- The exact struct layouts are hardware ABI and must match what DMA engines read/write.

Risks:
- These packed descriptor structs are wire-format/MMIO contracts; alignment, padding, or field-count changes are breaking changes.
- Macro naming is low-level and sparse; understanding often requires reading the `.c` consumer alongside it.

Study notes:
- This header is best treated as the descriptor schema for `ar9003_mac.c`.
- The `pad[8]` in `struct ar9003_txc` is not incidental; it preserves cache-line-sized descriptor layout expected by hardware.
