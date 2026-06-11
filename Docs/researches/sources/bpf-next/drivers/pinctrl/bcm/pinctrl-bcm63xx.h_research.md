# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm63xx.h

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm63xx.h`
- **Purpose:** Shared BCM63xx declarations and tiny helpers.
- **Important symbols/config:** `BCM63XX_BANK_GPIOS` fixed at 32; `struct bcm63xx_pinctrl_soc` supplies SoC-specific ops/tables; `BCM_PIN_GROUP()` expands to `PINCTRL_PINGROUP`; `bcm63xx_bank_pin()` normalizes a pin to its bank-local bit index.
- **Dependencies/integration:** Included by all BCM63xx variant drivers and the common implementation.
- **Behavior notes:** `struct bcm63xx_pinctrl` stores the shared regmap-backed state plus an opaque `driver_data` hook for per-SoC private data.
- **Risks:** Nothing dynamic here; the key constraint is that every BCM63xx driver in this subset assumes 32-GPIO bank granularity.
- **Study notes:** Small but central header; it explains why the family files all look similar.
