# Research: sources/bpf-next/net/wireless/reg.h

Source group: `group-004155-5d3a60f28920`
Grouped report: `Docs/researches/groups/group-004155-5d3a60f28920_research.md`

## `sources/bpf-next/net/wireless/reg.h`
Purpose: internal header for the regulatory subsystem, exposing public entry points and selected shared state/constants to the rest of `net/wireless`.

Important symbols/configuration:
- `enum ieee80211_regd_source`: identifies whether a regdomain came from internal DB, CRDA, or cached state.
- Extern/shared state: `cfg80211_regdomain`.
- API surface: `regulatory_hint_user()`, `regulatory_hint_indoor()`, `regulatory_netlink_notify()`, `wiphy_regulatory_register()`, `set_regdom()`, `regulatory_hint_found_beacon()`, `regulatory_hint_country_ie()`, `regulatory_hint_disconnect()`, `reg_reload_regdb()`, `reg_check_channels()`, DFS helpers, and `cfg80211_get_unii()`.
- `REG_PRE_CAC_EXPIRY_GRACE_MS`: exported regulatory timing constant.
- Certificate blobs for signed regdb builds: `shipped_regdb_certs`, `extra_regdb_certs`.

Dependencies:
- Depends only on `net/cfg80211.h`; implemented primarily by `reg.c`.

Integration role:
- Declares the hooks other wireless core code and drivers use to participate in regulatory state changes.
- Documents behavioral expectations around country IEs, beacon hints, indoor mode, and DFS propagation.

Risks:
- Several declarations are part of cross-file contracts with heavy locking/context assumptions; misuse can cause subtle bugs.
- Comments describe intended behavior, but callers still need to satisfy context rules such as process context or RTNL in specific functions.

Study notes:
- Read as the contract layer for `reg.c`.
- The comments are useful because they encode policy rationale not obvious from call sites alone.
