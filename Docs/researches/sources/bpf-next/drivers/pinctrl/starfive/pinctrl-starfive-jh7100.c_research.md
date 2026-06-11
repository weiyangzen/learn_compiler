# Research: sources/bpf-next/drivers/pinctrl/starfive/pinctrl-starfive-jh7100.c

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/starfive/pinctrl-starfive-jh7100.c`
- Full pinctrl + GPIO + IRQ driver for JH7100. It owns DT parsing, mux programming, pad control, gpiochip registration, IRQ chip logic, and signal-group-dependent GPIO exposure.
- Important register models:
  - GPIO interrupt block: `GPIOIS/IBE/IEV/IE/IC/RIS/MIS`.
  - Per-GPIO output/data config: `GPON_DOUT_CFG`, `GPON_DOEN_CFG`.
  - Input selection registers starting at `GPI_CFG_OFFSET`.
  - Pad control bitfields for slew, bias, input enable, Schmitt, and drive strength.
  - Global `IO_PADSHARE_SEL` selecting one of several signal groups.
- DT pinmux encoding is custom. Helpers `starfive_pinmux_to_gpio/dout/doen/din()` unpack a packed `u32` layout; `starfive_dt_node_to_map()` builds generic groups/functions dynamically and accepts either `pinmux` or plain `pins` arrays.
- Pinctrl and pinconf integration:
  - Uses generic group/function helpers after populating them from DT.
  - Supports standard configs plus custom `starfive,strong-pull-up`.
  - `starfive_set_mux()` programs GPIO output enable/data and optional input routing.
- GPIO integration:
  - Exposes 64 GPIOs only when the active signal group maps GPIO-capable pads; `pin_base` is chosen at probe from `IO_PADSHARE_SEL`.
  - Direction helpers also manipulate pad control to keep input/bias consistent with GPIO mode.
- IRQ integration: chained parent IRQ, custom immutable `irq_chip`, hardware init masking/clearing interrupts, and two-bank `MIS` scanning for 64 GPIOs.
- Risks:
  - GPIO availability depends on the runtime signal group; group `0` disables usable GPIO numbering via `PAD_INVALID_GPIO`.
  - `dt_node_to_map()` mutates generic pinctrl state at DT parse time under a mutex; duplicated group/function names would be problematic.
  - Register programming assumes DT `pinmux` values are correct; there is little validation beyond array presence.
- Study notes: this driver is self-contained, unlike JH7110. The key hardware abstraction is that muxing is largely routed through GPIO config and padshare selection rather than a separate per-pin alternate-function matrix.
