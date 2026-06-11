# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ani.h

Source group: `group-002752-0e13ad6937cf`
Grouped report: `Docs/researches/groups/group-002752-0e13ad6937cf_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ani.h`
- Purpose: public constants and state structures for ANI.
- Important symbols/configuration: trigger thresholds (`ATH9K_ANI_*TRIG_*`), RSSI thresholds, ANI period/poll interval, command bits in `enum ath9k_ani_cmd`, `struct ath9k_mib_stats`, `struct ath9k_ani_default`, `struct ar5416AniState`, and `struct ar5416Stats`.
- Integration role: supplies the policy constants and per-device state layout consumed by `ani.c` and lower hardware code. `BEACON_RSSI(ahp)` abstracts the current RSSI source.
- Dependencies: relies on `struct ath_hw` users elsewhere for embedding `ar5416AniState`/stats and on register-programming code that interprets ANI command bits.
- Risks: these are effectively tuning constants baked into the driver; changing them affects radio performance and may have chipset-specific consequences. `ah_mibStats` is a macro alias into `stats.ast_mibstats`, so structure layout assumptions matter.
- Study notes: this header is the compact summary of ANI policy. It is the quickest place to see the thresholds that drive the adaptation logic in `ani.c`.
