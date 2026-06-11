# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/core.h

Source group: `group-002729-2ac2fc84fba6`
Grouped report: `Docs/researches/groups/group-002729-2ac2fc84fba6_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/core.h`
- Purpose: Main shared driver header defining global enums, per-device/per-radio structures, feature flags, firmware/board metadata, and public core APIs.
- Important symbols/config: `struct ath11k_base` is the SOC-wide anchor; `struct ath11k` is per-radio runtime state; `enum ath11k_hw_rev`, `enum ath11k_dev_flags`, PM/recovery constants, skb control blocks (`ATH11K_SKB_CB`, `ATH11K_SKB_RXCB`), BDF/SMBIOS definitions, and many feature-specific embedded states (`ce`, `wow`, `thermal`, `spectral`, `cfr`, firmware stats).
- Dependencies: Pulls in almost every ath11k subsystem header and many Linux networking/kernel interfaces.
- Integration role: Shared schema for all `.c` files in this subset. `core.c` populates the structures, bus code stores IRQs/resources in them, CE/DBR/CFR/debug code hangs feature state off them, and inline helpers normalize firmware-path generation and bus-name formatting.
- Risks: This header mixes transport, firmware, mac80211, recovery, and debug state, so field lifetime/locking rules are easy to violate. Several fields are guarded by specific mutex/spinlock comments; ignoring them would be dangerous.
- Study notes: The comments on lock protection are valuable. For navigation, separate SOC-wide `ath11k_base` concerns from per-radio `ath11k` concerns before reading call paths.
