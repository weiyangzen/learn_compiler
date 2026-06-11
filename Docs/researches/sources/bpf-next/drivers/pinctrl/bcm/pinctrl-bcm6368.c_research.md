# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm6368.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm6368.c`
- **Purpose:** BCM6368 pinctrl/pinmux driver with a small basemode multiplexer (`GPIO` vs `UART1`) plus per-pin overlay bits.
- **Important symbols/config:** `BCM6368_MODE_REG`, `BCM6368_BASEMODE_REG`, `BCM6368_BASEMODE_{GPIO,UART1}`; pins 30-33 are marked as basemode-controlled via `drv_data`; `struct bcm6368_function` carries both `basemode` and per-pin output-direction mask.
- **Dependencies/integration:** Uses BCM63xx shared probe plus a `regmap_field` covering the basemode register.
- **Behavior notes:** Basemode functions clear overlay mode bits for the whole group and then write the basemode field. Non-basemode functions set one MODE bit and, if needed, force basemode back to GPIO first.
- **Risks:** The post-mux direction loop again indexes `bcm6368_pins[pin].number` by loop index rather than by `pg->pins[pin]`, so GPIO direction programming is visibly tied to the wrong hardware pins for multi-pin groups like `uart1_grp`.
- **Study notes:** This file shows the BCM63xx family’s third mux style: a shared basemode field instead of per-pin basemode masks.
