# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/initvals.c

Source group: `group-002747-9acc4111092e`
Grouped report: `Docs/researches/groups/group-002747-9acc4111092e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/initvals.c`
- Purpose: stores and applies large chip/radio/mode-specific initial register tables used after reset to put MAC/PCU/PHY/RF blocks into a known-good state.
- Important symbols: data structs `ath5k_ini` and `ath5k_ini_mode`; large static tables such as `ar5210_ini`, `ar5211_ini`, `ar5212_ini_common_start`, per-radio tails like `rf5111_ini_mode_end`/`rf5413_ini_common_end`; execution helpers `ath5k_hw_ini_registers`, `ath5k_hw_ini_mode_registers`, `ath5k_hw_write_initvals`.
- Configuration logic: selection is driven by `ah->ah_version`, `ah->ah_radio`, and the requested driver mode. AR5212-family init is layered: mode-specific prelude, common block, radio-specific mode block, radio-specific common tail, then baseband gain table.
- Dependencies: relies on register names and bitfield helpers from `reg.h`, hardware identity from `ath5k.h`, and small waits via `AR5K_REG_WAIT`.
- Integration role: this file is the reset-time hardware programming database. Other runtime code assumes these defaults are in place before dynamic features like txpower, beaconing, DMA, and PCU configuration start modifying registers.
- Risks: correctness is table-driven and opaque; many literal register addresses and magic values are hardware-spec-derived, with a few explicit overrides for special radios (`RF2316`, `RF2317`); wrong table selection would misprogram the PHY/RF path in non-obvious ways.
- Study notes: treat this as declarative hardware firmware-in-C. The interesting executable logic is mostly the dispatch in `ath5k_hw_write_initvals`; the tables themselves are best studied by grouping them into MAC/PCU, PHY, and gain/power segments.
