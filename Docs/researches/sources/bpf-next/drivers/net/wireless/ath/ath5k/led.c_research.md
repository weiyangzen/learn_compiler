# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/led.c

Source group: `group-002747-9acc4111092e`
Grouped report: `Docs/researches/groups/group-002747-9acc4111092e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/led.c`
- Purpose: integrates ath5k with the Linux LED subsystem for software-controlled GPIO LEDs, using PCI subsystem IDs to choose board-specific LED pin/polarity.
- Important symbols: `ath5k_led_devices`, `ATH_LED`/`ATH_PIN`/`ATH_POLARITY`, `ath5k_led_enable`, `ath5k_led_off`, `ath5k_init_leds`, `ath5k_unregister_leds`, `ath5k_register_led`, `ath5k_led_brightness_set`.
- Configuration content: the PCI match table encodes laptop/vendor quirks by mapping subsystem IDs to a GPIO pin and active polarity. Registration creates separate `rx` and `tx` LED class devices with mac80211-provided triggers.
- Dependencies: Linux PCI and LED class APIs, `CONFIG_MAC80211_LEDS`, ath5k GPIO primitives from `gpio.c`, and `ath5k_hw` fields like `status`, `led_pin`, `led_on`, `rx_led`, `tx_led`.
- Integration role: higher-level user-visible LED behavior lives here, while actual GPIO operations are delegated to the hardware helpers. Probe/init code can call this to expose standardized LED triggers.
- Risks: behavior is only enabled for matched devices or explicitly marked software-LED cases; missing or incorrect PCI quirk entries mean no LED or inverted LED behavior; AHB builds skip PCI matching and therefore cannot use this path in the same way.
- Study notes: useful to distinguish from `gpio.c`: this file is policy and subsystem registration, not raw pin control.
