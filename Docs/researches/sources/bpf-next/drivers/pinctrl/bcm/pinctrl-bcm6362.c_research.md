# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm6362.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm6362.c`
- **Purpose:** BCM6362 pinctrl/pinmux driver with LED, MODE, CTRL, and BASEMODE routing, similar to BCM63268 but for a different register map.
- **Important symbols/config:** `BCM6362_LED_REG`, `MODE_REG`, `CTRL_REG`, `BASEMODE_REG`; pins that participate in NAND basemode store `BASEMODE_NAND` in `drv_data`; `struct bcm6362_function` selects which register family to drive.
- **Dependencies/integration:** Uses the shared BCM63xx core and generic per-pin DT pinconf mapping.
- **Behavior notes:** `bcm6362_set_gpio()` clears any basemode restriction, then resets either MODE/LED or CTRL depending on which bank the pin lives in. `bcm6362_pinctrl_set_mux()` applies that reset across the whole group before enabling the target function.
- **Risks:** `bcm6362_set_gpio()` computes `mask = bcm63xx_bank_pin(pin)` rather than `BIT(bcm63xx_bank_pin(pin))`, so its MODE/CTRL updates are visibly using raw pin indexes instead of bitmasks.
- **Study notes:** Compare directly with BCM63268: the structure is nearly identical, making deviations like the mask handling stand out quickly.
