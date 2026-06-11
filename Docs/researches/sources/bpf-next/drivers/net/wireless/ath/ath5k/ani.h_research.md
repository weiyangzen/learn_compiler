# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/ani.h

Source group: `group-002745-93b4d31b5abd`
Grouped report: `Docs/researches/groups/group-002745-93b4d31b5abd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/ani.h`
Purpose: public ath5k ANI definitions: thresholds, modes, state struct, and function declarations.

Important symbols/configuration:
- Threshold constants:
  - listen period and OFDM/CCK high/low triggers
  - RSSI high/low thresholds
  - max firstep/noise immunity levels.
- `enum ath5k_ani_mode`: off, manual-low, manual-high, auto.
- `struct ath5k_ani_state`: current tuning state plus running/last/summed counters for listen time and PHY errors.

Dependencies:
- Includes shared ath common definitions through `../ath.h`.
- Forward-declares `enum ath5k_phy_error_code`.

Integration role:
- Shared contract between ath5k core and `ani.c`; `struct ath5k_hw` embeds this state and higher layers call the declared entry points.

Risks:
- Thresholds are compile-time constants; changes affect algorithm behavior globally.
- The state struct mixes live control state and debug/statistics, so consumers should distinguish them carefully.

Study notes:
- This header is the compact map of the ANI subsystem: if reading `ani.c`, keep these thresholds and mode semantics nearby.
