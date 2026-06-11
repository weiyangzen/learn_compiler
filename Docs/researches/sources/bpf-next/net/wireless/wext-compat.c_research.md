# Research: sources/bpf-next/net/wireless/wext-compat.c

Source group: `group-004157-893af851014e`
Grouped report: `Docs/researches/groups/group-004157-893af851014e_research.md`

## `sources/bpf-next/net/wireless/wext-compat.c`

- Purpose: Wireless Extensions compatibility shim translating legacy `ioctl`-style WEXT operations into cfg80211 state changes and `rdev->ops` calls. It preserves old userspace tooling while cfg80211/nl80211 remains the native control path.
- Important symbols/configuration: top-level handlers such as `cfg80211_wext_giwname`, `cfg80211_wext_siwmode`, `cfg80211_wext_giwrange`, `cfg80211_wext_freq`, RTS/frag/retry/power/rate handlers, auth/key handlers, and PMKSA management. `cfg80211_set_encryption()` is the core internal helper for WEP/TKIP/CCMP/AES-CMAC key install/remove/default-key logic. `cfg80211_wext_handler` exports the final `iw_handler_def`.
- Dependencies: WEXT headers (`linux/wireless.h`, `net/iw_handler.h`), nl80211/cfg80211 headers, `cfg80211-wext.h`, and local `wext-compat.h`, `core.h`, `rdev-ops.h`. Most operations enter the cfg80211 lock with `guard(wiphy)` or `scoped_guard`.
- Integration role: this file is the adapter layer between obsolete WEXT semantics and cfg80211 internals. It delegates mode-specific work to managed/IBSS helpers declared elsewhere and uses `rdev_*` wrappers for driver operations so legacy ioctls still affect modern wireless devices where supported.
- Risks: semantic mismatch is the main theme. WEXT exposes a narrower, older model than nl80211, so the code drops precision, rejects newer concepts, and often special-cases only station/IBSS/monitor paths. Many handlers explicitly refuse MLO (`wdev->valid_links`) or return `-EOPNOTSUPP`.
- Risks: security/key handling is complex and stateful. `cfg80211_set_encryption()` caches WEP material in `wdev->wext.keys`, conditionally rejoins IBSS when privacy/default-key state changes, and mixes legacy expectations like “deleting a nonexistent key succeeds” with modern cfg80211 validation.
- Risks: some operations have non-obvious side effects. `siwtxpower` toggles rfkill software state; `siwmode` can invoke full interface-type transitions; `siwrate` builds a legacy-only bitrate mask; `wireless_stats` uses static storage under RTNL, which is safe for its assumptions but fragile if reused outside that locking model.
- Study notes: this is compatibility code, not a feature-growth area. When reading behavior, assume WEXT requests are being lossily mapped into cfg80211’s station-centric structures (`wdev->wext.connect`, `wdev->wext.keys`) rather than exercising the full nl80211 API surface.
