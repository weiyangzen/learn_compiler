# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/leds.h

Source group: `group-002854-096001ce2f86`
Grouped report: `Docs/researches/groups/group-002854-096001ce2f86_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/leds.h`
Purpose: LED-related types, constants, and public function declarations for RTL8187.

Important symbols/configuration:
- `RTL8187_LED_MAX_NAME_LEN` bounds LED class device names.
- Enumerates LED control methods: `LED_PIN_LED0`, `LED_PIN_LED1`, `LED_PIN_GPIO0`, `LED_PIN_HW`.
- Enumerates EEPROM customer IDs used to select LED policy.
- `struct rtl8187_led` packages device pointer, `led_classdev`, pin selection, name buffer, and `is_radio`.

Dependencies/integration:
- Only active under `CONFIG_RTL8187_LEDS`.
- Declares `rtl8187_leds_init()` and `rtl8187_leds_exit()`.

Risks:
- None beyond the narrow EEPROM-ID assumptions baked into the enum set.

Study notes:
- This header makes the LED policy data model explicit; most runtime behavior lives in `leds.c`.
