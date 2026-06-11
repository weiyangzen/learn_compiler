# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/mci.h

Source group: `group-002763-f1b1fb13675c`
Grouped report: `Docs/researches/groups/group-002763-f1b1fb13675c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/mci.h`
Purpose: MCI coexistence definitions header. It provides buffer sizes, coexistence limits, profile/status structs, counter-manipulation macros, and conditional prototypes/stubs.

Important symbols/configuration:
- Buffer/layout constants: `ATH_MCI_SCHED_BUF_SIZE`, `ATH_MCI_GPM_BUF_SIZE`, `ATH_MCI_GPM_MAX_ENTRY`.
- Coexistence policy constants: default BT period/duty/aggr limit, profile caps, priority thresholds, BT channel count, concurrent-TX hysteresis.
- Channel-map helpers: `MCI_GPM_SET_CHANNEL_BIT`, `MCI_GPM_CLR_CHANNEL_BIT`.
- Profile counters: `INC_PROF`, `DEC_PROF`, `NUM_PROF`.
- Data structs: `ath_mci_profile_info`, `ath_mci_profile_status`, `ath_mci_profile`, `ath_mci_buf`, `ath_mci_coex`.

Dependencies:
- `ar9003_mci.h` for MCI message constants and hardware interface.
- `CONFIG_ATH9K_BTCOEX_SUPPORT` gates real declarations vs no-op inline stubs.

Integration role:
- Defines the in-driver state model that `mci.c` mutates and that BT coexistence logic reads.
- Conditional stubs let the rest of ath9k call MCI helpers without ifdef noise.

Risks:
- `INC_PROF`/`DEC_PROF` encode policy assumptions about profile types and BDR vs EDR; misuse causes silent accounting skew.
- Profile limits are hard-coded and reflected in add-path admission control.
- The struct layout of `ath_mci_profile_info` is effectively shared with raw copied payload prefixes in `mci.c`.

Study notes:
- Use this header as the legend for `mci.c` counter updates.
- The “aggr limit in 0.24/0.25 ms” comments imply timing-sensitive policy units; verify against call sites when reasoning about performance.
