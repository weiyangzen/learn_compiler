# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_chip.c

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_chip.c`
- Purpose: chip-level hardware control for ZD1211/ZD1211B, including register I/O wrappers, EEPROM/POD parsing, PHY/HMAC init, channel changes, beacon interval programming, LED control, TSF reads, and radio/RX/TX enablement.
- Important symbols: `zd_chip_init_hw()`, `read_pod()`, `hw_reset_phy()`, `hw_init_hmac()`, `zd_chip_set_channel()`, `zd_chip_control_leds()`, `zd_ioread32v_locked()`/`zd_iowrite32a_locked()`; `inc_addr()` encodes the control-register byte-addressing vs other word-addressing split.
- Dependencies/integration: sits between `zd_mac` and `zd_usb`/`zd_rf`; uses mac80211 types (`wiphy`, interface types), EEPROM constants from `zd_chip.h`, and RF callbacks from `zd_rf.c`.
- Risks: many paths require `chip->mutex` plus PHY register lock discipline; several large magic register tables are ABI-sensitive; channel calibration arrays are indexed as `channel - 1`; `read_values()` tail extraction uses `i % 3`, which looks surprising and seems only obviously safe for the visible 14-channel callers.
- Study notes: init order is firmware-reg-base read -> disable GPI/interrupts -> read EEPROM feature bits -> PHY/HMAC reset -> RF init -> calibration table load -> ID print; zero-address entries in `zd_iowrite16a_locked()`/`zd_iowrite32a_locked()` are batch split markers, not real writes.
