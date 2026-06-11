# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_wcn7850.h

Source group: `group-002744-340014469737`
Grouped report: `Docs/researches/groups/group-002744-340014469737_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_wcn7850.h`
- Purpose: public declarations for the WCN7850 HAL implementation and exported chip-specific RX helpers.
- Important symbols: externs for `hal_wcn7850_ops`, `wcn7850_regs`, `ath12k_hal_tcl_to_wbm_rbm_map_wcn7850`, `ath12k_hw_hal_params_wcn7850`, plus prototypes matching the RX helper functions in `hal_wcn7850.c`.
- Dependencies: includes generic `../hal.h`, Wi-Fi 7 `hal_rx.h`, and local `hal.h`.
- Integration role: gives other ath12k Wi-Fi 7 modules access to the WCN7850 chip binding without exposing implementation details.
- Risks: function list is tightly coupled to `hal_wcn7850.c`; any helper added to `hal_ops` but not declared here would create inconsistency. Includes are broad for a small header, so transitive coupling is high.
- Study notes: useful as an index of what WCN7850-specific functionality is consumed elsewhere.
