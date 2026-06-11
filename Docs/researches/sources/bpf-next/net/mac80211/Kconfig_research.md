# Research: sources/bpf-next/net/mac80211/Kconfig

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/mac80211/Kconfig`
- Purpose: build-time configuration for the `mac80211` wireless stack, rate control selection, optional features, tests, and debug instrumentation.
- Important symbols/configuration: top-level `MAC80211`; rate control symbols `MAC80211_HAS_RC`, `MAC80211_RC_MINSTREL`, `MAC80211_RC_DEFAULT_*`, and string `MAC80211_RC_DEFAULT`; optional features `MAC80211_MESH`, `MAC80211_LEDS`, `MAC80211_DEBUGFS`, `MAC80211_MESSAGE_TRACING`, `MAC80211_KUNIT_TEST`; debug menu options like `MAC80211_VERBOSE_DEBUG`, `MAC80211_*_DEBUG`, and `MAC80211_STA_HASH_MAX_SIZE`.
- Dependencies: `MAC80211` depends on `CFG80211` and selects crypto/CRC support. Many debug options depend on `MAC80211_DEBUG_MENU`; mesh debug options also depend on `MAC80211_MESH`.
- Integration role: pure Kconfig metadata that shapes which mac80211 code paths, tests, tracepoints, and debugging aids are compiled into the kernel.
- Risks/study notes: several help texts explicitly warn that debug options are remotely triggerable and unsuitable for production. The default RC string is config-driven, so code consuming `ieee80211_default_rc_algo` must stay aligned with these symbol names.
