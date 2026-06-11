# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/leds.c

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/leds.c`
- **Purpose:** LED policy and LED subsystem integration for `b43`.
- **Important symbols/config:** `b43_led_turn_on/off()`, `b43_led_update()`, async worker `b43_leds_work()`, LED class callback `b43_led_brightness_set()`, SPROM-driven mapping in `b43_led_get_sprominfo()`/`b43_map_led()`, and lifecycle functions `b43_leds_register/init/exit/stop/unregister`.
- **Integration role:** Maps device/SPROM-specific LED meanings onto generic mac80211 triggers (`tx`, `rx`, `radio`, `assoc`) and drives GPIO bits via `B43_MMIO_GPIO_CONTROL`.
- **Dependencies:** LED subsystem, mac80211 LED trigger naming helpers, SPROM fields from the normalized bus device, and RF-kill/radio state from `b43_wldev`.
- **Behavioral notes:** Hardware state is updated in a work item queued from the LED subsystem callback; several default mappings are hardcoded when SPROM contains no LED info (`0xff` entries).
- **Risks:** LED semantics are board-specific and partially heuristic; state reads are intentionally racy but repaired by follow-up work; the code assumes up to four GPIO-backed LEDs.
- **Study notes:** This file is mostly policy glue. The meaningful hardware contract is “GPIO bit N active-high/low corresponds to LED behavior X”.
