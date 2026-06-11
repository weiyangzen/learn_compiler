# Research: sources/bpf-next/net/mac80211/drop.h

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/drop.h`
- Purpose: enumerates mac80211 RX drop reasons and encodes them as bitwise `ieee80211_rx_result` values tied to the generic skb drop-reason subsystem.
- Important symbols/configuration: `MAC80211_DROP_REASONS_UNUSABLE(R)` is the single source of reason names; the dual enums (`___mac80211_drop_reason` and `mac80211_drop_reason`) preserve sparse typing; `RX_RES_IS_UNUSABLE()` tests the subsystem class.
- Dependencies: `<net/dropreason.h>` and skb drop-reason encoding macros.
- Integration role: gives RX handlers precise, namespaced reasons for unusable frames while keeping `RX_CONTINUE` / `RX_QUEUED` in the same typed result space.
- Risks/study notes: numbering is layout-sensitive and partially documented by comments (`0x10`, `0x20`, etc.), so edits should preserve ordering unless all dependent tooling and diagnostics are updated.
