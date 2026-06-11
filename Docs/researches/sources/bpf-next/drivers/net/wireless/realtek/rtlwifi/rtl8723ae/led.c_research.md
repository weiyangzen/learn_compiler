# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/led.c

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/led.c`
Purpose: software LED control for RTL8723AE.

Important symbols/configuration:
- `rtl8723e_sw_led_on` / `rtl8723e_sw_led_off`: manipulate `REG_LEDCFG1`, `REG_LEDCFG2`, and sometimes `REG_MAC_PINMUX_CFG`.
- `_rtl8723e_sw_led_control`: collapses higher-level `led_ctl_mode` values into on/off behavior.
- `rtl8723e_led_control`: suppresses most LED activity when RF is off for reasons stronger than normal power save.

Dependencies:
- Uses rtlwifi debug/logging, power-state tracking, and register definitions from `reg.h`.

Integration role:
- Invoked through `rtl_hal_ops.led_control`; also used indirectly from `hw.c` during media changes and card disable.

Risks:
- Behavior is intentionally minimal: many LED actions collapse to always-on.
- Open-drain handling changes pinmux state and is OEM-dependent via `rtlpriv->ledctl.led_opendrain`.

Study notes:
- LED policy is mostly in `hw.c`/OEM customization; this file is the low-level register manipulator.
