# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/leds.c

Source group: `group-002854-096001ce2f86`
Grouped report: `Docs/researches/groups/group-002854-096001ce2f86_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/leds.c`
Purpose: Optional LED control for RTL8187 using the Linux LED subsystem.

Important symbols/configuration:
- Entire file is gated by `#ifdef CONFIG_RTL8187_LEDS`.
- `led_turn_on()` / `led_turn_off()` drive hardware through `GPIO0` or `PGSELECT` bits depending on `ledpin`.
- `rtl8187_led_brightness_set()` maps LED subsystem brightness events to delayed work, with special handling for the radio LED versus tx/rx blink LEDs.
- `rtl8187_leds_init()` chooses the physical LED control method from EEPROM customer ID and registers `radio`, `tx`, and `rx` classdevs.
- `rtl8187_leds_exit()` unregisters and cancels delayed work.

Dependencies/integration:
- Depends on mac80211, USB, EEPROM helpers, `rtl8187.h`, and local `leds.h`.
- Uses `priv->conf_mutex`, `priv->vif`, delayed work, and `wiphy_name()`-based LED naming.
- Init/exit are called from probe/disconnect in `dev.c`.

Risks:
- `rtl8187_led_brightness_set()` uses a function-static `radio_on`, so state is shared across instances rather than per-device.
- LED hardware access is skipped when `priv->vif` is unset or unspecified; that protects shutdown but may hide state transitions.
- Customer-ID mapping is vendor-driver-derived and incomplete by nature.

Study notes:
- Good example of policy split: EEPROM/customer ID decides pin, LED subsystem decides trigger semantics, delayed work performs serialized hardware I/O.
