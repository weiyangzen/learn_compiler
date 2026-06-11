# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/debug.h

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/debug.h`
Defines debugfs-enabled stat structures, increment macros, reset causes, ethtool support declarations, and no-op fallbacks when debugfs is disabled. Core ABI pieces are `ath_interrupt_stats`, `ath_tx_stats`, `ath_stats`, `ath9k_debug`, and enums like `ath_reset_type`; macros such as `TX_STAT_INC`, `RX_STAT_INC`, and `DFS_STAT_INC` style peers shape how the rest of the driver accounts events. It integrates instrumentation into fast paths with compile-time elimination when disabled. Study note: queue-indexed TX stats depend on the hardware queue map, so interpreting exported counters requires understanding QCU assignment, not just WME access category names.
