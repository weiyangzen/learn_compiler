# Research: sources/bpf-next/net/wireless/pmsr.c

Source group: `group-004155-5d3a60f28920`
Grouped report: `Docs/researches/groups/group-004155-5d3a60f28920_research.md`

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
