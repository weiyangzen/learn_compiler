# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/common-spectral.h

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/common-spectral.h`
Defines spectral-mode enums, raw radar/FFT packet layouts, the `ath_spec_scan_priv` state object, and helpers to decode packed magnitude/index metadata. Important configuration is `SPECTRAL_SCAN_BITMASK`, sample length macros, and the inline helpers `spectral_max_magnitude`, `spectral_max_index*`, and `spectral_bitmap_weight`. It is the format contract between hardware RX payload parsing and userspace/debugfs export code. Study note: comments explicitly warn that some packet structs are reference-only because hardware may emit variable-length frames; callers must use the length macros and correction logic rather than raw struct casts.
