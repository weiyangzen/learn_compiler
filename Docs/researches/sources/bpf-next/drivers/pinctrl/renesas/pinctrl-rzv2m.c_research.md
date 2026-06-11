# Research: sources/bpf-next/drivers/pinctrl/renesas/pinctrl-rzv2m.c

Source group: `group-003056-3f4be8516d00`
Grouped report: `Docs/researches/groups/group-003056-3f4be8516d00_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pinctrl-rzv2m.c`
- **Purpose:** Pin controller/GPIO driver for RZ/V2M, again reusing the generic Renesas pattern but with a different register model and simpler capability encoding.
- **Important symbols/configuration:** Port pins use compact `u32` descriptors via `RZV2M_GPIO_PORT_PACK`; dedicated pins use `RZV2M_SINGLE_PIN_PACK`. Capability bits distinguish bias/drive/slew and voltage-drive groups (`PIN_CFG_GRP_*`). `rzv2m_writel_we()` is the key helper for registers with upper-half write-enable bits.
- **Dependencies/integration:** Uses generic pinctrl/pinmux/pinconf and gpiochip registration, DT `pinmux`, and a single MMIO resource + enabled clock. No IRQ-chip integration is visible here.
- **Integration role:** Exposes mux and basic electrical settings for both muxed GPIO ports and a small set of dedicated pins. Electrical behavior is data-driven from drive-strength tables keyed by group type.
- **Risks:** `rzv2m_pinctrl_pinconf_set()` mutates `bit *= 2` inside per-config handling; if multiple configs are applied in one call, later cases could observe an already-shifted bit unless the earlier case returns or no later bit-based case is used. Validation for GPIO pins is lighter than in `rzg2l`, and there is no suspend/resume handling in the visible file.
- **Study notes:** The useful mental model is “PFSEL chooses function, `DO/OE/IE` drive GPIO behavior, `PUPD/DRV/SR` handle electrical config.” Dedicated pins are treated as pseudo-port `22` with shared `DRV/SR` registers.
