# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/led.c

Source group: `group-002870-09b82094e470`
Grouped report: `Docs/researches/groups/group-002870-09b82094e470_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/led.c`
- Purpose: software LED control for the device, implemented via GPIO/MMIO register writes rather than a generic LED subsystem wrapper.
- Important symbols: `rtl92ee_sw_led_on()`, `rtl92ee_sw_led_off()`, internal `_rtl92ee_sw_led_control()`, and public `rtl92ee_led_control()`.
- Dependencies: uses `rtl_priv`, `rtl_ps_ctl`, `REG_GPIO_PIN_CTRL`, and LED enums from shared rtlwifi headers; `rtl92ee_led_control()` gates behavior on RF-off reasons from power-save state.
- Integration role: called from hardware init/media-state/power-state paths to reflect link/power state on the device LED.
- Risks: only `LED_PIN_LED0` is implemented; `LED_PIN_GPIO0` and `LED_PIN_LED1` are effectively no-ops. In `rtl92ee_sw_led_off()`, `ledcfg |= ~BIT(21)` sets nearly all bits, which looks unsafe and likely unintended for a register update.
- Study notes: compare this file with `_rtl92ee_gen_refresh_led_state()` and `_rtl92ee_set_media_status()` in `hw.c` to see when LED state changes are triggered.
