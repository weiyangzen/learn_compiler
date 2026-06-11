# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/wow.h

Source group: `group-002737-286b2596407b`
Grouped report: `Docs/researches/groups/group-002737-286b2596407b_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/wow.h`
- Purpose: small WoW support header for ath11k. It declares the driver-side WoW state container, the RFC1042 SNAP header used by pattern conversion, PM-related constants, and the WoW function prototypes.
- Important symbols/config: `struct ath11k_wow` stores `max_num_patterns`, wakeup completion, and published `wiphy_wowlan_support`; `struct rfc1042_hdr` matches the LLC/SNAP header inserted during 802.3 -> 802.11 pattern conversion; `ATH11K_WOW_RETRY_NUM`, `ATH11K_WOW_RETRY_WAIT_MS`, and `ATH11K_WOW_PATTERNS` bound suspend retry/pattern behavior.
- Dependencies/integration: included by WoW implementation and likely by core/mac code that stores WoW state in `struct ath11k`. The `#ifdef CONFIG_PM` split matches the ath12k-style build pattern where WoW objects are only linked under PM support.
- Risks: the non-`CONFIG_PM` branch exposes only no-op stubs for a subset of functions, so callers must tolerate WoW being compiled out. `ATH11K_WOW_PATTERNS` is a driver-side ceiling that must stay aligned with firmware capability and `wiphy_wowlan_support.n_patterns`.
- Study notes: this file is mostly interface glue; the actual behavior lives in `wow.c` and the WMI contracts in `wmi.h`.
