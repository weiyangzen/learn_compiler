# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/pmc.c

Source group: `group-002767-97b2f1961065`
Grouped report: `Docs/researches/groups/group-002767-97b2f1961065_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/pmc.c`
- Purpose: small power-management helper layer for BMPS entry/exit and keep-alive configuration.
- Important symbols/config: `WCN36XX_BMPS_FAIL_THREHOLD` tracks repeated BMPS entry failures; `wcn36xx_pmc_enter_bmps_state()` calls firmware BMPS entry, updates `vif_priv->pw_state`, resets or increments `bmps_fail_ct`, and toggles `IEEE80211_VIF_BEACON_FILTER`; `wcn36xx_pmc_exit_bmps_state()` reverses state on exit; `wcn36xx_enable_keep_alive_null_packet()` wraps the HAL keep-alive request with `WCN36XX_HAL_KEEP_ALIVE_NULL_PKT`.
- Dependencies: relies on `wcn36xx.h` for device/vif types and logging, plus SMD helpers declared elsewhere. It also calls `ieee80211_connection_loss()` on repeated BMPS failures.
- Integration role: `main.c` uses these helpers from config/power-save transitions and after association to enable firmware keepalive.
- Risks/study notes: the `TODO` in BMPS entry shows transmit-drain sequencing is not handled here. The failure counter check uses `vif_priv->bmps_fail_ct++ == WCN36XX_BMPS_FAIL_THREHOLD`, which behaves like a fourth-failure trigger if the counter starts at zero. `wcn36xx_pmc_exit_bmps_state()` does not inspect a firmware return code and treats software state as authoritative.
