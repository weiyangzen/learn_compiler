# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/btcoex.h

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/btcoex.h`
Defines BT coexistence constants, GPIO assignments, stomp/scheme enums, and the persistent state structs `ath9k_hw_mci`, `ath9k_hw_aic`, and `ath_btcoex_hw`. Important configuration values include `ATH_BTCOEX_BMISS_THRESH`, power limits, weight array sizes, and stomp types such as `ATH_BTCOEX_STOMP_LOW_FTP`/`ATH_BTCOEX_STOMP_AUDIO`. It is the ABI between coexistence control code and the rest of ath9k/hardware code, especially for scheme selection and register-image storage. Study note: many fields are effectively hardware state caches, so consumers must preserve chip-specific invariants rather than treating them as generic software policy.
