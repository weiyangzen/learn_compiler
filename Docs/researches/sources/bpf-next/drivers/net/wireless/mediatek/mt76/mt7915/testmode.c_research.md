# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/testmode.c

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/testmode.c`
- Purpose: implements NL80211 testmode support for MT7915 PHYs: entering/leaving test state, TX/RX frame test flows, continuous TX, frequency offset, TX power control, slot/IPG timing, and statistics dumping.
- Important symbols: state handlers `mt7915_tm_set_state()`, `mt7915_tm_set_params()`, `mt7915_tm_dump_stats()`, register backup/override in `mt7915_tm_reg_backup_restore()`, MCU command emitters using `struct mt7915_tm_cmd`, and RF-test flow `mt7915_tm_set_tx_cont()`.
- Dependencies: common MT76 testmode state/attrs, MCU command helpers, rate helpers like `cfg80211_calculate_bitrate()`, and register macros from `regs.h`; interacts with monitor VIF and MAC timing registers.
- Integration role: bridges userspace testmode controls to firmware ATE/RF-test commands and direct register overrides needed for controlled manufacturing or lab testing.
- Risks: mixes direct register mutation with firmware test commands; backup storage is lazily allocated and restored only on OFF transitions; TX length/IPG math depends on current rate/channel state and can silently mis-shape traffic if inputs are inconsistent.
- Study notes: separate “MCU-only” operations (`ATE_CTRL`, `RF_TEST`) from “direct register” operations (`TMAC`, `AGG`, `RFCR`) to understand which behavior is firmware-mediated versus host-forced.
