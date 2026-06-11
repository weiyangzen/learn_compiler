# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/led.c

Source group: `group-002877-c77c56d32509`
Grouped report: `Docs/researches/groups/group-002877-c77c56d32509_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/led.c`

- Purpose: chip-specific software LED control for RTL8821AE and RTL8812AE, plus policy mapping from generic LED events to register writes.
- Important symbols/configuration:
  - Per-chip GPIO/register sequences: `rtl8821ae_sw_led_on/off` and `rtl8812ae_sw_led_on/off`.
  - Policy layer: `_rtl8821ae_sw_led_control` maps `enum led_ctl_mode` to on/off actions, and `rtl8821ae_led_control` suppresses activity LEDs while RF is off for reasons stronger than power-save.
  - Register choices differ by chip: 8821AE primarily manipulates `REG_LEDCFG2`/`REG_LEDCFG1`, while 8812AE chooses LED register by pin and also uses `REG_MAC_PINMUX_CFG` for open-drain mode.
- Dependencies:
  - Uses rtlwifi core helpers/macros from `../wifi.h`, `../pci.h`, local `reg.h`, `led.h`.
  - Depends on `rtlpriv->ledctl.led_opendrain`, `rtlpriv->ledctl.sw_led0`, `rtlhal->hw_type`, and `ppsc->rfoff_reason`.
- Integration role:
  - Called from hardware init and generic LED-control paths to provide user-visible link/power indication.
  - `hw.c`’s `_rtl8821ae_gen_refresh_led_state` and media-status code choose between 8812 and 8821 LED helpers through this module.
- Risks:
  - The 8812 off-path contains a likely bug: in `rtl8812ae_sw_led_off`, `ledreg &= 0xd0` mutates the register address variable rather than `ledcfg`; that would redirect the subsequent write to the wrong register value.
  - LED semantics are hardware-specific and use bitwise magic without symbolic field names, making regressions easy.
  - Only a subset of `ledaction` values have effect; TX/RX/survey/start-to-link are dropped by `_rtl8821ae_sw_led_control`.
- Study notes:
  - Compare 8821 vs 8812 paths side by side; the file intentionally supports both families.
  - If debugging LED behavior, inspect `led_opendrain` handling first because it changes both register choice and pinmux behavior.
