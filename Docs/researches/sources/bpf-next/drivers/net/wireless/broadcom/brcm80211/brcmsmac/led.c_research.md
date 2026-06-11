# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/led.c

Source group: `group-002788-416363a4b1b8`
Grouped report: `Docs/researches/groups/group-002788-416363a4b1b8_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/led.c`
Purpose: integrates a board-defined “radio enabled” LED with the Linux LED subsystem and BCMA GPIO ownership.

Important symbols/configuration:
- SPROM-driven LED selection constants: `BRCMS_LED_NO`, `BRCMS_LED_BEH_MASK`, `BRCMS_LED_AL_MASK`, `BRCMS_LED_RADIO`.
- `brcms_radio_led_ctrl()`: raw GPIO on/off helper.
- `brcms_led_brightness_set()`: LED subsystem callback.
- `brcms_led_register()/brcms_led_unregister()`: lifecycle hooks.

Dependencies:
- mac80211 helpers such as `ieee80211_get_radio_led_name()`.
- BCMA chipcommon GPIO provider via `bcma_drv_cc`.
- SPROM GPIO behavior fields `gpio0..gpio3`.
- Linux LED and GPIO consumer/provider APIs.

Integration role:
- Called from driver probe/remove in `mac80211_if.c`.
- Exposes one LED class device named `brcmsmac-<wiphy>:radio` if SPROM marks a GPIO as radio LED.

Risks:
- Error path after `led_classdev_register()` failure leaks the requested GPIO descriptor in this function; only the successful remove path frees it.
- LED selection is limited to four SPROM GPIO descriptors and only the first matching “radio enabled” entry.
- Brightness handling is effectively boolean; nonzero brightness maps to GPIO 1.

Study notes:
- Board policy lives in SPROM, not hardcoded tables.
- `GPIO_ACTIVE_LOW` is inferred from SPROM polarity, so `gpiod_set_value()` still uses logical values.
