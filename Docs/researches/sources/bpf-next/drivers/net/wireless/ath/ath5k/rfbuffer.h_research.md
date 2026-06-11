# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/rfbuffer.h

Source group: `group-002749-5866ec690c2a`
Grouped report: `Docs/researches/groups/group-002749-5866ec690c2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/rfbuffer.h`
- Purpose: declarative RF-bank metadata for ath5k analog/RF programming. It defines how packed “RF buffer” banks map to logical RF control fields and provides default per-mode bank contents.
- Important symbols: `struct ath5k_ini_rfbuffer` holds bank/control-register/default values for A/B/G modes; `struct ath5k_rfb_field` describes bit length/offset/column in packed bank payloads; `struct ath5k_rf_reg` maps logical register indexes to bank fields; `enum ath5k_rf_regs_idx` is the common logical register namespace.
- Dependencies: consumed by RF init/tuning code elsewhere, plus register definitions in `reg.h`. The header itself is data-heavy and ABI-like for internal driver programming.
- Integration role: bridges chip-specific RF layouts (`rf_regs_*`) with common tuning code, letting later code update “logical” knobs such as `AR5K_RF_OB_2GHZ` or `AR5K_RF_XPD_SEL` without hardcoding bit offsets per chip.
- Risks: huge amount of literal packed data and bit positions; a single offset/value mistake would silently misprogram analog behavior. The duplicated `rfb_2317`/`rfb_2417` tables are explicitly temporary workarounds.
- Study notes: treat this as a hardware description table. First understand the three structs and the enum, then inspect one chipset family end-to-end (`rf_regs_5112[a]` plus `rfb_5112[a]`) before comparing variants.
