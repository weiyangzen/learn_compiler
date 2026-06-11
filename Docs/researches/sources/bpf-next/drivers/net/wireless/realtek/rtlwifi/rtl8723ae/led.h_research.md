# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/led.h

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/led.h`
Purpose: header for LED control functions.

Important symbols/configuration:
- Declares `rtl8723e_sw_led_on`, `rtl8723e_sw_led_off`, `rtl8723e_led_control`.

Dependencies:
- Consumed by `hw.c`, `sw.c`, `trx.c`.

Integration role:
- Small interface boundary between generic rtlwifi events and RTL8723AE LED register programming.

Risks:
- Header guard still uses `RTL92CE` naming, which signals copy-forward lineage and can confuse maintenance.

Study notes:
- No policy here; only function declarations.
