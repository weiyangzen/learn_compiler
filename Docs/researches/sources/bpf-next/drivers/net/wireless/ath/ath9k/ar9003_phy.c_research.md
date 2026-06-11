# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_phy.c

Source group: `group-002757-0263cfbacc03`
Grouped report: `Docs/researches/groups/group-002757-0263cfbacc03_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_phy.c`
- Purpose: core AR9003 PHY/baseband implementation: channel/synth programming, spur mitigation, INI application, ANI, radar/spectral scan, antenna diversity, rate power initialization, TX99, and BB watchdog handling.
- Important symbols: `ar9003_hw_attach_phy_ops()` wires this file into `ath_hw_private_ops`/`ath_hw_ops`; `ar9003_hw_set_channel()`, `ar9003_hw_process_ini()`, `ar9003_hw_fast_chan_change()`, and `ar9003_hw_set_channel_regs()` are the main channel-programming path; `ar9003_hw_ani_control()` drives adaptive noise immunity; `ar9003_hw_spur_mitigate_*()` handles spur workarounds; `ar9003_hw_bb_watchdog_*()` implements hang detection and recovery policy.
- Dependencies: `hw.h`, `ar9003_phy.h`, `ar9003_eeprom.h`, many chip-revision predicates, INI arrays stored on `struct ath_hw`, and external helpers such as `ath9k_hw_apply_txpower()`, `ath9k_hw_get_channel_centers()`, `ath9k_hw_wait()`, and EEPROM accessors.
- Integration role: this file is the central PHY backend for the AR9300 family. It translates channel mode and chip revision into register programs, exports per-feature ops to the rest of the driver, and encapsulates many hardware errata/workaround paths.
- Risks: very high revision-specific complexity; many decisions hinge on exact chip IDs and clock source; fast channel change only reloads subsets of INI state; watchdog recovery hardcodes signature values and reset policy; ANI writes thresholds relative to cached INI defaults, so stale cache or unexpected reset ordering would be dangerous.
- Study notes: start at `ar9003_hw_attach_phy_ops()` to see what services this file owns. Then read `ar9003_hw_process_ini()` and `ar9003_hw_set_channel()` for bring-up, followed by `ar9003_hw_ani_control()` and the watchdog helpers for runtime adaptation/recovery.
