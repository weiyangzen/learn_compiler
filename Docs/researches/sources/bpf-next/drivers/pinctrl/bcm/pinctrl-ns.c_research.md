# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-ns.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-ns.c`
- **Purpose:** Northstar (`ns`) pinmux-only driver for a small set of multifunction pins, with chipset-specific filtering for BCM4708/4709/53012.
- **Important symbols/config:** Per-pin/group/function tables carry chipset bitmasks (`FLAG_BCM4708`, etc.); a single control register resource named `cru_gpio_control` backs mux changes.
- **Dependencies/integration:** Uses generic pinctrl/pinmux helper registration; DT compatible selects the chipset flag, then probe filters pins/groups/functions to only those supported on that SoC.
- **Behavior notes:** `ns_pinctrl_set_mux()` ignores `func_select` and simply clears the bits for all pins in the chosen group, implying the hardware model is “clear GPIO ownership to hand the pins to the dedicated function.”
- **Risks:** Correctness depends on the static chipset masks and on the assumption that each supported group maps cleanly to the same “clear these bits” operation regardless of function name. Group/function add helpers are called without checking their return values.
- **Study notes:** This is a minimalist pinmux driver: most of the logic is compatibility filtering, not hardware programming complexity.
