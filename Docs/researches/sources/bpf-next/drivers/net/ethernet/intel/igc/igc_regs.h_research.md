# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_regs.h

Source group: `group-002518-4dada6fe5775`
Grouped report: `Docs/researches/groups/group-002518-4dada6fe5775_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_regs.h`
- Purpose: register map and MMIO access macros for the `igc` driver.
- Important symbols: register offsets for control/status, RX/TX rings, RSS/filtering, stats, TSN/PTP/PTM blocks, and MMIO helpers `wr32`, `rd32`, `wrfl`, `array_wr32`, `array_rd32`.
- Configuration role: defines the ABI between driver code and device registers, including timer/timestamp registers (`IGC_SYSTIM*`, `IGC_TXSTMP*`, `IGC_TS*`) and TSN registers (`IGC_TQAVCTRL`, `IGC_TXQCTL`, `IGC_STQT`, `IGC_ENDQT`).
- Dependencies: assumes a live `struct igc_hw *hw` in scope for the access macros; relies on `igc_rd32` implementation elsewhere.
- Integration role: central include consumed by `igc_ptp.c`, `igc_tsn.c`, and likely most other `igc` source; changes here affect all hardware programming.
- Risks: macro-based register IO is scope-sensitive and easy to misuse; wrong offsets or bit definitions would silently break multiple subsystems; `wr32` protects against removed hardware only via null-ish `hw_addr`.
- Study notes: use this as the decoding table while reading feature code; the PTP/PTM and TSN blocks are especially relevant for this subset.
