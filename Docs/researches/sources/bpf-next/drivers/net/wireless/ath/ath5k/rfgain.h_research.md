# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/rfgain.h

Source group: `group-002749-5866ec690c2a`
Grouped report: `Docs/researches/groups/group-002749-5866ec690c2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/rfgain.h`
- Purpose: static RF gain initialization and gain-optimization ladder definitions for ath5k radios.
- Important symbols: `struct ath5k_ini_rfgain` maps `AR5K_RF_GAIN(n)` registers to per-band values; arrays `rfgain_5111`, `rfgain_5112`, `rfgain_2413`, `rfgain_2316`, `rfgain_5413`, `rfgain_2425` are 64-step tables. `struct ath5k_gain_opt_step` and `struct ath5k_gain_opt` describe runtime gain-adjust ladders; `rfgain_opt_5111` and `rfgain_opt_5112` encode parameter tuples and effective gain deltas.
- Dependencies: register macro `AR5K_RF_GAIN()`, runtime gain-calibration logic elsewhere, and RF logical register indexes from the broader ath5k RF code.
- Integration role: provides the lookup tables that reset/init and gain recalibration routines consume to seed RF gain state and walk dynamic attenuation adjustments.
- Risks: largely opaque hardware constants with minimal semantic labeling. The ladder parameters are positional and chip-specific, so misuse across chip families would be easy and hard to diagnose.
- Study notes: distinguish “initial tables” from “optimization ladders.” The macro `AR5K_GAIN_CHECK_ADJUST()` shows the expected runtime contract: compare measured gain window against current gain and step the ladder when out of range.
