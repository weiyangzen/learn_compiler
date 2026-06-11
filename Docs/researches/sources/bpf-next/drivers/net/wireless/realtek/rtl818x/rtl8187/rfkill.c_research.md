# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/rfkill.c

Source group: `group-002854-096001ce2f86`
Grouped report: `Docs/researches/groups/group-002854-096001ce2f86_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/rfkill.c`
Purpose: Hardware rfkill polling and state reporting for RTL8187.

Important symbols/configuration:
- `rtl8187_is_radio_enabled()` samples GPIO state by manipulating `GPIO0` and reading `GPIO1`, masked by `priv->rfkill_mask`.
- `rtl8187_rfkill_init()` sets initial state and starts wiphy rfkill polling.
- `rtl8187_rfkill_poll()` re-samples under `conf_mutex` and updates `wiphy_rfkill_set_hw_state()` on changes.
- `rtl8187_rfkill_exit()` stops polling.

Dependencies/integration:
- Depends on USB/mac80211 plus `rtl8187.h` and `rfkill.h`.
- `priv->rfkill_mask` is chosen during EEPROM parsing in `rtl8187_probe()`.

Risks:
- Naming is slightly confusing: `rtl8187_is_radio_enabled()` feeds `priv->rfkill_off`, and printed strings describe switch position rather than availability.
- GPIO probing is side-effectful because it writes `GPIO0` before reading `GPIO1`.

Study notes:
- The driver uses polling rather than interrupts for rfkill, matching the hardware simplicity shown here.
