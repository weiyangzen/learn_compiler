# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/led.c

Source group: `group-002874-dc1577dd4b67`
Grouped report: `Docs/researches/groups/group-002874-dc1577dd4b67_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/led.c`
- Purpose: software LED control for RTL8723BE.
- Important symbols: `rtl8723be_sw_led_on()`, `rtl8723be_sw_led_off()`, `_rtl8723be_sw_led_control()`, `rtl8723be_led_control()`.
- Dependencies: register constants from `reg.h`, LED pin/action enums from shared rtlwifi headers, and `rtlpriv->ledctl.led_opendrain`.
- Integration role: `hw.c` and higher-level ops use this to reflect link/power state.
- Risks: raw register bit-twiddling varies by pin and open-drain mode; unsupported pins just log. The policy layer intentionally suppresses many LED actions while RF is off for power-save reasons.
- Study notes: only `LED_PIN_LED0` and `LED_PIN_LED1` are materially implemented.
