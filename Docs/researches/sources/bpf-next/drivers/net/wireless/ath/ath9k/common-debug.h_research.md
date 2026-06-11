# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/common-debug.h

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/common-debug.h`
Defines shared RX statistics structure and conditionally compiled stubs for common debug helpers. `struct ath_rx_stats` is the important ABI piece: RX packet/byte totals, detailed error counters, PHY error histogram, and spectral counters. It integrates shared debug collection with both core driver and per-device debugfs code while compiling to no-ops when `CONFIG_ATH9K_COMMON_DEBUG` is off. Study note: the field set matches what `common-debug.c` exports and what `debug.c`/spectral code increments, so consumers should treat it as a stable accounting schema.
