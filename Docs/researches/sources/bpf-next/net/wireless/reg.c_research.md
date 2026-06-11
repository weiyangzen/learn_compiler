# Research: sources/bpf-next/net/wireless/reg.c

Source group: `group-004155-5d3a60f28920`
Grouped report: `Docs/researches/groups/group-004155-5d3a60f28920_research.md`

## `sources/bpf-next/net/wireless/reg.c`
Purpose: full cfg80211 regulatory subsystem implementation: regulatory request intake, regdb/CRDA loading, rule validation and intersection, per-wiphy channel flag updates, beacon/country-IE hints, DFS propagation, and restoration logic.

Important symbols/configuration:
- Global state: `cfg80211_regdomain`, `cfg80211_world_regdom`, `last_request`, `reg_requests_list`, beacon lists, indoor state, CRDA timeout state, firmware regdb pointer `regdb`.
- Built-in world domain: `world_regdom` with baseline 2.4/5/60 GHz rules.
- Request processing: `reg_process_hint_*()` for CORE/USER/DRIVER/COUNTRY_IE, `queue_regulatory_request()`, `reg_todo()` work item.
- Regdb path: `valid_regdb()`, `query_regdb_file()`, `regdb_fw_cb()`, `reg_reload_regdb()`, `set_regdom()`.
- Rule math: `reg_rules_intersect()`, `regdom_intersect()`, `reg_get_max_bandwidth()`, `freq_reg_info()`, `map_regdom_flags()`.
- Per-channel enforcement: `handle_channel*()`, `handle_band*()`, `update_all_wiphy_regulatory()`, `reg_check_channels()`.
- Hint sources: `regulatory_hint_user()`, `regulatory_hint()`, `regulatory_hint_country_ie()`, `regulatory_hint_found_beacon()`, `regulatory_hint_disconnect()`.
- Self-managed devices: `regulatory_set_wiphy_regd*()`, `reg_process_self_managed_hint()`.
- DFS sharing: `reg_dfs_domain_same()`, `regulatory_propagate_dfs_state()`, `cfg80211_check_and_end_cac()`.

Dependencies:
- Heavy integration with cfg80211 core, nl80211 notifications, driver ops wrappers, workqueues, RCU, RTNL, firmware loading, key verification, faux devices, and channel helpers.
- Compile-time feature branches for `CONFIG_CFG80211_CRDA_SUPPORT`, `CONFIG_CFG80211_REQUIRE_SIGNED_REGDB`, and cellular hint support.

Integration role:
- This is the policy engine that converts regulatory sources into concrete per-channel flags and power limits across all registered wiphys.
- It mediates conflicts among world defaults, user overrides, driver-provided domains, AP country IEs, beacon hints, and self-managed device domains.
- It also maintains asynchronous interactions with userspace/regdb delivery and notifies nl80211 about regulatory changes.

Risks:
- Concurrency is complex: RTNL, RCU, spinlocks, delayed work, and async firmware callbacks all interact.
- Memory ownership is subtle for regdomains and requests; many paths hand off or free `rd`/request objects conditionally.
- Regulatory correctness bugs can either over-restrict devices or, worse, enable illegal operation.
- `handle_channel_adjacent_rules()` and AUTO_BW handling contain nuanced bandwidth logic that is easy to regress.
- Restore paths preserve or discard user/module preferences depending on flags; that behavior is nontrivial and stateful.

Study notes:
- Start from `queue_regulatory_request()` -> `reg_todo()` -> `reg_process_hint()` -> `set_regdom()` -> `update_all_wiphy_regulatory()`.
- Separate three concerns while reading: source selection, rule computation/intersection, and per-channel application.
- The firmware DB parsing code is effectively binary tooling/ABI logic for `regulatory.db`; field sizes and endianness matter.
