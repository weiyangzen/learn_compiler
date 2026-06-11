# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/leds.h

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/leds.h`
- **Purpose:** LED data structures and conditional API surface.
- **Important symbols/config:** `struct b43_led`, `struct b43_leds`, `B43_MAX_NR_LEDS`, SPROM encoding bits (`B43_LED_BEHAVIOUR`, `B43_LED_ACTIVELOW`), and `enum b43_led_behaviour`.
- **Integration role:** Gives `b43_wl` a fixed set of logical LEDs (`tx`, `rx`, `radio`, `assoc`) while allowing board/SPROM remapping at registration time.
- **Dependencies:** Real definitions depend on `CONFIG_B43_LEDS`; stub inline functions remove call-site clutter when LEDs are disabled.
- **Risks:** Behavior enum includes a `B43_LED_WEIRD` placeholder comment, suggesting incomplete semantic clarity for some SPROM values.
- **Study notes:** Helpful for understanding the split between logical LED roles and physical GPIO/SPROM mappings.
