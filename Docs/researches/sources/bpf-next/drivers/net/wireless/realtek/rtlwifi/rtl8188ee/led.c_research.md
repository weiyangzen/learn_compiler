# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/led.c

Source group: `group-002863-c2788b5b38cc`
Grouped report: `Docs/researches/groups/group-002863-c2788b5b38cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/led.c`
- Purpose: software LED control for RTL8188EE, mapping abstract LED actions to MAC LED configuration registers.
- Important symbols/configuration: `rtl88ee_sw_led_on()`, `rtl88ee_sw_led_off()`, `_rtl88ee_sw_led_control()`, `rtl88ee_led_control()`, and use of `REG_LEDCFG1`, `REG_LEDCFG2`, `REG_MAC_PINMUX_CFG`.
- Dependencies: `rtl_priv` state for `led_opendrain`, `rtl_ps_ctl` to suppress some LED actions while RF is off, and LED action enums from the wider rtlwifi core.
- Integration role: hardware-specific LED backend called from `hw.c` and generic link/power events.
- Risks: entirely register-bit driven with little abstraction; only a subset of `ledaction` values is handled explicitly, so many states collapse to “on” or no-op. Open-drain handling changes pinmux state and is easy to break.
- Study notes: behavior is intentionally simple: link/power-on/no-link map to LED on, power-off maps to off, and RF-off policy filters some actions before they reach the pin logic.
