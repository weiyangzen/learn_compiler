## `sources/bpf-next/net/wireless/nl80211.h`
Purpose: internal `cfg80211`/`nl80211` interface header for netlink-facing wireless control and event reporting. It exposes init/exit hooks, helpers for building generic-netlink messages, request parsers, and a large set of async notification entry points used by the rest of `net/wireless`.

Important symbols/configuration:
- `nl80211_init()`, `nl80211_exit()`: subsystem lifecycle.
- `nl80211hdr_put()`: generic-netlink message header builder; central for all outbound nl80211 messages.
- `wdev_id()`: composes a stable 64-bit ID from `wireless_dev::identifier` and `wiphy_idx`; this is the ABI-visible `NL80211_ATTR_WDEV` encoding.
- `nl80211_parse_chandef()` and `nl80211_parse_random_mac()`: shared parsers for user-supplied attributes.
- Event senders like `nl80211_notify_wiphy()`, `nl80211_send_scan_msg()`, `nl80211_send_connect_result()`, `nl80211_radar_notify()`, `nl80211_send_port_authorized()`, `nl80211_mlo_reconf_add_done()`.
- `nl80211_pmsr_start()` ties peer measurement request handling in `pmsr.c` into nl80211 command dispatch.

Dependencies:
- Depends on `core.h` types and many cfg80211/nl80211 kernel structures.
- Consumed by implementation files such as `ocb.c`, `pmsr.c`, and `reg.c`.

Integration role:
- This is the narrow waist between cfg80211 internal state machines and the nl80211 userspace ABI.
- Inline helpers wrap common event types (`NL80211_CMD_REG_CHANGE`, `NL80211_CMD_WIPHY_REG_CHANGE`) to keep callers consistent.

Risks:
- ABI-sensitive: changing message composition or attribute semantics affects userspace.
- `wdev_id()` encoding is widely depended on; any layout change would be breaking.
- Parsers here are security-sensitive because they interpret netlink input.

Study notes:
- Read alongside nl80211 command handlers and userspace-visible `include/uapi/linux/nl80211.h`.
- Track which functions are request parsers vs notification emitters; that split explains most call paths.

## `sources/bpf-next/net/wireless/ocb.c`
Purpose: minimal cfg80211-side implementation of OCB (Outside the Context of a BSS) join/leave operations.

Important symbols/configuration:
- `cfg80211_join_ocb()`: validates interface type, driver capability, and `setup->chandef.chan`, then calls `rdev_join_ocb()` and caches the chosen chandef in `wdev->u.ocb.chandef`.
- `cfg80211_leave_ocb()`: validates interface type, driver capability, and current connection state, then calls `rdev_leave_ocb()` and clears cached chandef.

Dependencies:
- Uses `net/cfg80211.h` public types plus internal `nl80211.h`, `core.h`, and `rdev-ops.h`.
- Delegates actual hardware work to driver ops wrappers `rdev_join_ocb()` / `rdev_leave_ocb()`.

Integration role:
- Thin policy/state layer between nl80211/cfg80211 requests and per-driver OCB implementations.
- Cached OCB chandef is later relevant to regulatory enforcement (`reg.c` checks `wdev->u.ocb.chandef`).

Risks:
- State cache only updates on success; callers must not assume partial progress.
- OCB is hard-disabled for non-`NL80211_IFTYPE_OCB` interfaces and when drivers omit ops.

Study notes:
- This file is intentionally small; most behavior lives in driver ops and shared channel/regulatory code.
- The `lockdep_assert_wiphy()` tells you callers must already hold the wiphy lock.

## `sources/bpf-next/net/wireless/of.c`
Purpose: reads device-tree frequency constraints and disables unsupported channels on a wiphy accordingly.

Important symbols/configuration:
- `wiphy_read_of_freq_limits()`: looks up `ieee80211-freq-limit` on the device node, parses it as `(start_khz, end_khz)` pairs, validates each range, and applies limits.
- `wiphy_freq_limits_valid_chan()`: tests whether a channel’s 20 MHz bandwidth fits any supplied range.
- `wiphy_freq_limits_apply()`: walks all bands/channels and sets `IEEE80211_CHAN_DISABLED` on channels outside DT limits.
- Exported via `EXPORT_SYMBOL`, so drivers can call it during setup.

Dependencies:
- Depends on OF/device-tree APIs, cfg80211 channel/range helpers, and `core.h`.
- Uses `cfg80211_does_bw_fit_range()` for policy rather than duplicating bandwidth math.

Integration role:
- Early hardware/platform filtering layer before broader regulatory handling.
- Complements regulatory logic: DT can permanently narrow what a platform may use even if regdb would otherwise allow a channel.

Risks:
- Only checks 20 MHz fit; if a platform intended narrower/wider semantics, this code does not model that.
- Misformatted DT property disables the whole limit parse and logs an error.
- It irreversibly marks channels disabled in-place for the current wiphy state.

Study notes:
- Useful when distinguishing board-level RF restrictions from country/regdb restrictions.
- The code is conservative: any invalid property element aborts parsing and reports failure.

## `sources/bpf-next/net/wireless/pmsr.c`
Purpose: nl80211/cfg80211 peer measurement (PMSR) request parsing, driver dispatch, result reporting, and request lifetime management. The visible measurement type here is FTM.

Important symbols/configuration:
- `pmsr_parse_ftm()`: validates FTM request attributes against `wiphy.pmsr_capa`, fills `cfg80211_pmsr_request_peer::ftm`, and emits detailed `extack` errors.
- `pmsr_parse_peer()`: parses one peer block, reuses `info->attrs` to decode nested chandef attributes with `nl80211_parse_chandef()`, then dispatches type-specific parsers.
- `nl80211_pmsr_start()`: top-level nl80211 handler; counts peers, enforces `max_peers`, handles timeout and MAC randomization, allocates flexible request storage, calls `rdev_start_pmsr()`, tracks request on `wdev->pmsr_list`, and returns cookie via extack.
- `cfg80211_pmsr_complete()` / `cfg80211_pmsr_report()`: emit completion/result netlink events using `nl80211hdr_put()` and `wdev_id()`.
- `cfg80211_pmsr_wdev_down()` / `cfg80211_release_pmsr()` / `cfg80211_pmsr_free_wk()`: cleanup and abort scheduling when interface or netlink owner disappears.

Dependencies:
- Depends on cfg80211 core types, nl80211 helpers, and driver-op wrappers in `rdev-ops.h`.
- Uses list management, workqueues, spinlocks, netlink attribute builders, and tracepoints.

Integration role:
- Bridges userspace nl80211 peer measurement requests to driver `start_pmsr` / `abort_pmsr` ops.
- Maintains cookie-based asynchronous request ownership and result delivery back to the originating netlink port.

Risks:
- `pmsr_parse_peer()` deliberately reuses `genl_info::attrs`; safe only because outer attrs are no longer needed afterward.
- Request lifetime is subtle: completion and abort paths synchronize through `pmsr_lock` and `nl_portid == 0` conventions.
- Some unsupported option cases set `extack` without returning immediately (`request_lci`, `request_civicloc`), which is worth verifying against intended semantics.
- Result message sizing assumes LCI/civic location are “reasonably short”; oversize payloads fall back to ratelimited error logging.

Study notes:
- Follow the cookie and `nl_portid` fields end-to-end; they are the core ownership model.
- The FTM parser is capability-driven and a good reference for how nl80211 validates complex nested requests.

## `sources/bpf-next/net/wireless/radiotap.c`
Purpose: generic radiotap header iterator implementation exported to the rest of the kernel.

Important symbols/configuration:
- `rtap_namespace_sizes[]` and `radiotap_ns`: built-in alignment/size table for standard radiotap fields.
- `ieee80211_radiotap_iterator_init()`: validates header version/length, sets parser state, and skips extended bitmap words.
- `find_ns()`: resolves vendor namespace descriptors against caller-supplied vendor namespace tables.
- `ieee80211_radiotap_iterator_next()`: core iterator; handles present-bit scanning, alignment padding, vendor namespaces, namespace resets, extended bitmaps, and boundary checks.
- Exported functions: `ieee80211_radiotap_iterator_init` and `ieee80211_radiotap_iterator_next`.

Dependencies:
- Uses cfg80211 radiotap iterator structs from public headers and low-level helpers like `get_unaligned_le16/32`.
- No direct dependency on the rest of cfg80211 wireless state; this is a reusable parser utility.

Integration role:
- Supports consumers that need to inspect monitor/radiotap metadata without duplicating parser logic.
- Encodes ABI knowledge of standard radiotap field sizes/alignment and vendor namespace traversal.

Risks:
- Boundary and alignment handling are critical; malformed radiotap input must only yield `-EINVAL`/`-ENOENT`.
- Unknown fields in the standard namespace terminate iteration with `-ENOENT`; unknown vendor namespaces are exposed as raw vendor namespace items instead.
- Pointer math is done with `unsigned long`; correctness depends on careful max-length checks throughout.

Study notes:
- The iterator returns payload pointers that may be unaligned; callers must use unaligned access helpers.
- The special handling for `RADIOTAP_NAMESPACE`, `VENDOR_NAMESPACE`, and `EXT` explains most of the complexity.

## `sources/bpf-next/net/wireless/rdev-ops.h`
Purpose: inline wrapper layer around `cfg80211_ops`, adding tracing, light argument checks/defaulting, and a stable internal call surface for cfg80211 core code.

Important symbols/configuration:
- Hundreds of `rdev_*` wrappers mirror driver ops, e.g. `rdev_scan`, `rdev_connect`, `rdev_join_ocb`, `rdev_start_pmsr`, `rdev_abort_pmsr`, `rdev_get_channel`, `rdev_set_hw_timestamp`, `rdev_assoc_ml_reconf`.
- Optional-op wrappers commonly default to `-EOPNOTSUPP` or no-op, e.g. `rdev_set_qos_map`, `rdev_start_radar_detection`, `rdev_set_pmk`.
- Trace hooks follow a common pattern: `trace_rdev_*` before op call, `trace_rdev_return_*` after.

Dependencies:
- Depends on `net/cfg80211.h`, `core.h`, and `trace.h`.
- Every wrapper assumes the corresponding function pointer signature in `rdev->ops`.

Integration role:
- Central indirection layer used throughout `net/wireless` instead of calling `rdev->ops` directly.
- Standardizes tracing and error semantics, making driver behavior visible to ftrace/tracepoints.
- Encapsulates small policy checks, e.g. `rdev_scan()` rejects inconsistent SSID count/pointer combinations.

Risks:
- This header is effectively infrastructure ABI inside cfg80211; wrappers must exactly match driver op expectations.
- A few wrappers encode subtle defaults or fallbacks that can affect behavior if copied incorrectly elsewhere.
- Because this is header-only inline code, mistakes fan out widely at compile time.

Study notes:
- Treat it as a map of all cfg80211 driver capabilities.
- When studying a feature, find its `rdev_*` wrapper here, then locate callers and the underlying `cfg80211_ops` implementation in drivers.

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
