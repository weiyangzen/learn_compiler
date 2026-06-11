# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ani.c

Source group: `group-002752-0e13ad6937cf`
Grouped report: `Docs/researches/groups/group-002752-0e13ad6937cf_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ani.c`
- Purpose: Adaptive Noise Immunity implementation for ath9k. It monitors PHY/MIB error rates and tunes OFDM/CCK receive sensitivity knobs to trade off noise rejection versus weak-signal reception.
- Important symbols: static tuning tables `ofdm_level_table` and `cck_level_table`; `ath9k_ani_reset()`, `ath9k_hw_ani_monitor()`, `ath9k_hw_set_ofdm_nil()`, `ath9k_hw_set_cck_nil()`, `ath9k_ani_restart()`, and MIB helpers `ath9k_enable_mib_counters()` / `ath9k_hw_disable_mib_counters()`.
- Dependencies/integration: uses hardware register macros (`REG_READ/WRITE`, `AR_PHY_ERR_*`, `AR_MIBC`), chip revision predicates (`AR_SREV_*`), driver stats/config in `struct ath_hw`, and lower-level `ath9k_hw_ani_control()` from the hardware ops layer.
- Behavior: counters are sampled over listen time, converted to OFDM/CCK error rates, and compared against thresholds from `ani.h`. The code both raises immunity on high error rates and lowers it conservatively when the channel looks clean.
- Risks: tuning is heavily revision- and mode-dependent; wrong thresholds or reset cadence can hurt sensitivity or stability. The logic assumes valid listen time and correct hardware counter semantics. There is also a visible style issue: a stray trailing-whitespace line in `ath9k_hw_ani_monitor()` but no functional effect.
- Study notes: read with `ani.h` and the hardware ANI control implementation. The comments explaining MRC/CCK and weak-signal tradeoffs are useful context for why ANI treats OFDM and CCK differently.
