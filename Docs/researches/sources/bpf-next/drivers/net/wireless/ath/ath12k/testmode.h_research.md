# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/testmode.h

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/testmode.h`
- Purpose: public declaration layer for testmode support, with compile-time stubs when `CONFIG_NL80211_TESTMODE` is disabled.
- Important symbols/config: exported APIs are `ath12k_tm_wmi_event_unsegmented()`, `ath12k_tm_process_event()`, and `ath12k_tm_cmd()`. The `#ifdef CONFIG_NL80211_TESTMODE` gate defines whether real code or inert inline stubs are compiled.
- Dependencies: `core.h` and `hif.h` for core ath12k types; the event prototype references `struct ath12k_wmi_ftm_event`.
- Integration role: lets the rest of the driver call testmode hooks unconditionally without sprinkling preprocessor guards elsewhere.
- Risks: the disabled-path `ath12k_tm_cmd()` returns `0`, so callers cannot distinguish “feature compiled out” from “success”; that is intentional kernel-style behavior but worth noting during debugging.
- Study notes: this header is the contract boundary; all behavior lives in `testmode.c`.
