# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/mac.c

Source group: `group-002765-ef76bcabe055`
Grouped report: `Docs/researches/groups/group-002765-ef76bcabe055_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/mac.c`
- Purpose: programs MAC-layer registers and firmware key-management commands for rate control, QoS/EDCF, addressing, operating mode, beacon timing, retries, and per-channel transmit power.
- Initialization/config helpers include `carl9170_init_mac()`, `carl9170_set_qos()`, `carl9170_set_slot_time()`, `carl9170_set_mac_rates()`, `carl9170_set_rts_cts_rate()`, and `carl9170_set_dyn_sifs_ack()`. Most batch writes use `carl9170_regwrite_begin()/finish()` to minimize command traffic.
- Addressing and mode setup center on `carl9170_set_mac_reg()`, `carl9170_mod_virtual_mac()`, `carl9170_update_multicast()`, and `carl9170_set_operating_mode()`. The driver models one “main” VIF that determines CAM/MAC mode, with additional VIFs represented via ACK-table slots.
- Beacon timing is handled by `carl9170_set_beacon_timers()`, which derives `global_beacon_int` and `global_pretbtt` from the active VIF topology and role. It enforces a lower bound and encodes DTIM / AP / IBSS / STA-PS bits into MAC registers.
- Security integration: `carl9170_upload_key()` and `carl9170_disable_key()` package `fwcmd.h` key commands; `carl9170_set_mac_tpc()` uses EEPROM-derived power tables populated by `phy.c`.
- Risks: several hard-coded magic values lack local explanation. Mode logic is role-sensitive and easy to regress, especially around monitor/sniffer behavior and software decryption fallbacks.
