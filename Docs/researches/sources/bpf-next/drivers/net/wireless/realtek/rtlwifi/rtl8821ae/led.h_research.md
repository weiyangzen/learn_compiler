# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/led.h

Source group: `group-002877-c77c56d32509`
Grouped report: `Docs/researches/groups/group-002877-c77c56d32509_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/led.h`

- Purpose: LED-control interface for the rtl8821ae subdriver.
- Important symbols/configuration:
  - Declares per-chip raw LED helpers (`rtl8821ae_sw_led_on/off`, `rtl8812ae_sw_led_on/off`) and the generic policy entry point `rtl8821ae_led_control`.
- Dependencies:
  - Depends on external enum/type definitions for `struct ieee80211_hw`, `enum rtl_led_pin`, and `enum led_ctl_mode`.
- Integration role:
  - Lets `hw.c` and other rtlwifi components call into chip-specific LED implementation without knowing register details.
- Risks:
  - No comments on semantics or chip split; callers must know when using raw `sw_led_*` helpers is appropriate versus `rtl8821ae_led_control`.
- Study notes:
  - Read together with `led.c`; the header is a thin declaration layer and carries no extra policy.
