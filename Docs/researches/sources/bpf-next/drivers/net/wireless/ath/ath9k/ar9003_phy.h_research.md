# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_phy.h

Source group: `group-002757-0263cfbacc03`
Grouped report: `Docs/researches/groups/group-002757-0263cfbacc03_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_phy.h`
- Purpose: hardware ABI header for AR9003 PHY/radio/baseband registers and bitfields, including PAPRD, watchdog, spectral scan, antenna diversity, BT coexistence, and RTT-related definitions.
- Important symbols/configuration: register block bases (`AR_CHAN_BASE`, `AR_AGC_BASE`, `AR_SM_BASE`, etc.) organize the file; large groups of `AR_PHY_*`, `AR_BTCOEX_*`, `AR_MCI_*`, and PAPRD macros define the bit-level programming interface used by the `.c` files in this subset.
- Dependencies: all implementation files here depend on this header for register offsets and field masks. Many macros are revision-sensitive and require `struct ath_hw *`-aware predicates such as `AR_SREV_9462()` and `AR_SREV_9565()`.
- Integration role: this is the common register vocabulary for AR9003-family code. It is effectively part of the driver’s hardware ABI, because callers embed these constants directly into register access sequences.
- Risks: macro density is very high; several definitions are context-sensitive rather than pure constants, and some macros depend on an `ah` symbol being in scope instead of taking a formal parameter, which makes misuse easy; duplicated names and per-revision address aliases increase maintenance risk.
- Study notes: do not read this linearly. Use it as an indexed map: first identify the register block used by a caller (`CHAN`, `AGC`, `SM`, `GLB`, `PAPRD`), then resolve the exact field macros it touches.
