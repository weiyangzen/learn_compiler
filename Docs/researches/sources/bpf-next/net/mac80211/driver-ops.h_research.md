# Research: sources/bpf-next/net/mac80211/driver-ops.h

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/driver-ops.h`
- Purpose: primary wrapper layer for mac80211-to-driver callbacks, mostly as `static inline` helpers with tracepoints, lockdep assertions, guards, and fallback semantics.
- Important symbols/configuration: `check_sdata_in_driver()` and `get_bss_sdata()` are foundational; wrappers cover config, scan, keying, stats, PS/TWT, channel switch, remain-on-channel, NAN, PMSR, forwarding-path offload, link activation, debugfs hooks, and chanctx driver presence tracking.
- Dependencies: `net/mac80211.h`, `ieee80211_i.h`, `trace.h`, optional debugfs modules, FIPS checks, and many driver callback pointers in `local->ops`.
- Integration role: nearly every mac80211 subsystem calls into drivers through this header, so it encodes common conventions such as “inactive link => no-op”, “missing op => `-EOPNOTSUPP` or silent fallback”, and “set/clear `ctx->driver_present` around chanctx add/remove/switch”.
- Risks/study notes: behavior is intentionally non-uniform across wrappers, so callers must know which APIs no-op, which return errors, and which require `IEEE80211_SDATA_IN_DRIVER`; many helpers also normalize AP_VLAN to the parent AP via `get_bss_sdata()`.
