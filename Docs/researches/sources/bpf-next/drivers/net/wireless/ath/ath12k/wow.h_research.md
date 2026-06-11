# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wow.h

Source group: `group-002745-93b4d31b5abd`
Grouped report: `Docs/researches/groups/group-002745-93b4d31b5abd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wow.h`
Purpose: small interface/header for ath12k WoW support, defining retry/pattern limits, runtime WoW state, packet-pattern storage, RFC1042 header layout, and PM-gated function declarations.

Important symbols/configuration:
- Constants: `ATH12K_WOW_RETRY_NUM`, `ATH12K_WOW_RETRY_WAIT_MS`, `ATH12K_WOW_PATTERNS`.
- `struct ath12k_wow` holds per-device WoW state exposed to `wiphy`.
- `struct ath12k_pkt_pattern` is the intermediate pattern+mask format used during Ethernet-to-802.11 conversion.
- `struct rfc1042_hdr` is packed and used in pattern translation.
- `#ifdef CONFIG_PM` provides real declarations; otherwise stubs collapse WoW init/enable/wakeup to no-ops.

Dependencies:
- Pulls `WOW_MAX_PATTERN_SIZE` from `wmi.h` implicitly through include ordering in consumers.
- Expects `struct ath12k` and `struct ieee80211_hw` from other ath12k/mac80211 headers.

Integration role:
- Public interface consumed by ath12k PM/mac80211 glue.
- Encapsulates the minimum shared state used by `wow.c` and higher-level suspend/resume registration.

Risks:
- Pattern buffer sizes are tightly coupled to firmware WMI constants.
- Non-PM builds silently stub most behavior; callers must tolerate successful no-op semantics.

Study notes:
- Pair this with `wow.c`; the header is intentionally thin and mostly documents the operational surface.
