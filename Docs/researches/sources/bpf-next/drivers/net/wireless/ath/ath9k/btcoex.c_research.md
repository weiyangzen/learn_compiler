# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/btcoex.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/btcoex.c`
Provides low-level Bluetooth coexistence programming for 2-wire, 3-wire, and MCI hardware variants, including register presets, GPIO muxing, and stomp/weight control. Important pieces are `ath9k_hw_init_btcoex_hw`, scheme selection in `ath9k_hw_btcoex_init_scheme`, enable/disable paths, `ath9k_hw_btcoex_set_weight`, and chipset-specific weight tables `ar9003_wlan_weights`/`mci_wlan_weights`. It depends directly on `hw.h` register macros, chip revision predicates, GPIO helpers, and `struct ath_btcoex_hw`; its role is to translate common coexistence policy into hardware register state. Risks are hardware-revision-specific behavior, polarity inversions and GPIO mappings, mutable concurrent-TX weighting, and silent misconfiguration if scheme/capability detection is wrong.
