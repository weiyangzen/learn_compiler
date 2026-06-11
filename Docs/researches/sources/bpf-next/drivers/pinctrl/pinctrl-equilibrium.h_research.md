# Research: sources/bpf-next/drivers/pinctrl/pinctrl-equilibrium.h

Source group: `group-003017-6e57b18f17d1`
Grouped report: `Docs/researches/groups/group-003017-6e57b18f17d1_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-equilibrium.h`
- Purpose: local hardware-definition header for the Equilibrium driver, providing register offsets, helper macros, and the driver-private struct layout shared across the `.c` file.
- Important symbols: pad-control offsets (`REG_PUEN`, `REG_PDEN`, `REG_SRC`, `REG_DCC*`, `REG_OD`, `REG_AVAIL`), GPIO offsets (`GPIO_*`), `PARSE_DRV_CURRENT`, IRQ mode constants, `EQBR_GPIO_MODE`, `funcs_util_ops`, and structs `gpio_irq_type`, `eqbr_pin_bank`, `eqbr_gpio_ctrl`, `eqbr_pinctrl_drv_data`.
- Dependencies/integration: tightly coupled to `pinctrl-equilibrium.c`; the struct layout is effectively the internal ABI for bank discovery, generic gpiochip registration, and DT-built function/group bookkeeping.
- Risks/study notes: the header encodes the assumption that drive current uses 2 bits per pin (`PARSE_DRV_CURRENT`, `DRV_CUR_PINS`), so any future silicon variant with a different field width would need both macro and driver logic updates. It is not a standalone public interface; changes here directly affect runtime register interpretation.
