# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/rng.c

Source group: `group-002764-61ce7ce21b00`
Grouped report: `Docs/researches/groups/group-002764-61ce7ce21b00_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/rng.c`
Purpose: exposes ath9k hardware entropy as a Linux `hwrng`. Important symbols: `ath9k_rng_data_read()` samples `AR_PHY_TST_ADC` after programming PHY test-observation muxes; `ath9k_rng_read()` handles partial reads, retry delays, and `-EIO`; `ath9k_rng_start/stop()` register/unregister the device only on `AR_SREV_9300_20_OR_LATER`. Dependencies/integration: depends on power-save wrappers, PHY test-register macros from `ar9003_phy.h`, and `struct ath_softc` state (`rng_last`, `rng_ops`). Risks/study notes: entropy filtering is heuristic (`!= 0`, `!= 0xffff`, not equal to last sample), so failures degrade to backoff sleeps; only newer chips are supported.
