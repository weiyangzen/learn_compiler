# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/debug.h

Source group: `group-002738-15c2b21ce464`
Grouped report: `Docs/researches/groups/group-002738-15c2b21ce464_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debug.h`
- Purpose: debug-mask definitions, logging macros, and conditional prototypes.
- Important symbols/config:
  - `enum ath12k_debug_mask` includes CE/DP/WMI/etc. categories and `ATH12K_DBG_ANY`.
  - Macros `ath12k_warn`, `ath12k_hw_warn`, `ath12k_dbg`, `ath12k_generic_dbg`.
  - Extern module params: `ath12k_debug_mask`, `ath12k_ftm_mode`.
  - `CONFIG_ATH12K_DEBUG` stubs compile out debug helpers cleanly.
- Dependencies: `trace.h`, device/core types.
- Integration role: lightweight front-end used everywhere to gate or normalize logs.
- Risks:
  - Macro-based gating means side effects in debug arguments would still execute before the macro if written incorrectly; current call sites appear straightforward.
- Study notes: `ath12k_dbg()` checks the mask before calling `__ath12k_dbg()`, minimizing formatting cost.
