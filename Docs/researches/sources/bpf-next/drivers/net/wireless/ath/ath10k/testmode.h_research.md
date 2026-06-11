# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/testmode.h

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/testmode.h`
- Purpose: public testmode interface with config-guarded declarations.
- Important symbols: `ath10k_testmode_destroy()`, `ath10k_tm_event_wmi()`, `ath10k_tm_cmd()`, plus no-op stubs when `CONFIG_NL80211_TESTMODE` is disabled.
- Configuration: compile-time feature gating keeps callers simple.
- Dependencies: `core.h`, SKB/mac80211 types in function signatures.
- Integration role: lets the broader driver call into testmode code without scattering `#ifdef`s.
- Risks/study notes: when disabled, commands return success-like no-ops in some cases (`ath10k_tm_cmd()` returns 0), so feature absence is silent at compile time.
