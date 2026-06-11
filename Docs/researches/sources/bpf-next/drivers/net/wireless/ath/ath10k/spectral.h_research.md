# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/spectral.h

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/spectral.h`
- Purpose: public spectral-scan interface and config types for ath10k.
- Important symbols: `struct ath10k_spec_scan`, `enum ath10k_spectral_mode`, and the feature-gated function declarations.
- Configuration: under `CONFIG_ATH10K_SPECTRAL`, real functions are exposed; otherwise no-op inline stubs keep callers simple.
- Dependencies: `spectral_common.h` and ath10k types referenced in function signatures.
- Integration role: isolates optional spectral support behind compile-time guards while keeping the rest of the driver buildable.
- Risks/study notes: stubbed-out behavior means callers must tolerate silent success with no spectral functionality when the config is disabled.
