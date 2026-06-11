# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/led.c

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/led.c`
Purpose: software LED control for the PCIe variant.

Important symbols/configuration: `rtl92de_sw_led_on()`, `rtl92de_sw_led_off()`, and `rtl92de_led_control()`. LED programming is register-driven via `REG_LEDCFG*`, with special handling for device IDs `0x8176` and `0x8193`, plus open-drain mode handling.

Dependencies/integration: called from hardware/media-status flows in `hw.c` through the driver’s `ops->led_control` hook.

Risks/study notes: `LED_PIN_LED1` on-path writes `REG_LEDCFG2` after reading `REG_LEDCFG1`, which is unusual enough to verify if debugging LED1 behavior. Most LED actions collapse to simple on/off rather than richer blink patterns.
