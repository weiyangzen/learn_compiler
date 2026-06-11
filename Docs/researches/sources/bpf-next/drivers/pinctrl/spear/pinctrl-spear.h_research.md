# Research: sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear.h

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear.h`
- Purpose: shared SPEAr pinmux data-model header.
- Important symbols: `struct spear_pmx_mode`, `struct spear_muxreg`, `struct spear_gpio_pingroup`, `struct spear_modemux`, `struct spear_pingroup`, `struct spear_function`, `struct spear_pinctrl_machdata`, `struct spear_pmx`.
- Dependencies: used by `pinctrl-spear.c` and SoC-specific SPEAr pin table sources.
- Integration role: describes the table-driven mux architecture: groups contain pins plus one or more `modemux` entries, each mapping supported SoC modes to register writes.
- Macro layer: `DEFINE_MUXREG`, `DEFINE_2_MUXREG`, and `GPIO_PINGROUP` help build static mux tables; `SPEAR_PIN_0_TO_101` and `SPEAR_PIN_102_TO_245` are reusable pin descriptor blocks.
- Risks: many fields are mutable pointers rather than `const`, so table data can be patched at init time via `pmx_init_addr`; that flexibility also means accidental mutation is possible.
- Study notes: `pmx_readl`/`pmx_writel` wrap regmap and are the only low-level accessors the core uses.
