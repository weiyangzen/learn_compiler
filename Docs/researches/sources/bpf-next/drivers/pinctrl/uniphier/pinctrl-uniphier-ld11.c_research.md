# Research: sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-ld11.c

Source group: `group-003068-bc99b8ebc9d5`
Grouped report: `Docs/researches/groups/group-003068-bc99b8ebc9d5_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-ld11.c`

- Purpose: LD11 SoC description layer. It is almost entirely declarative: pin metadata, mux groups, function-to-group mapping, GPIO mux policy, and the platform driver wrapper.
- Important symbols/configuration: `uniphier_ld11_pins[]` encodes each pin’s input-enable presence, drive-control index/type, pull-control index, and pull direction through `UNIPHIER_PINCTRL_PIN`; `uniphier_ld11_groups[]` mixes peripheral groups and `UNIPHIER_PINCTRL_GROUP_GPIO(...)` GPIO ranges; `uniphier_ld11_pindata` sets `.caps = UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`.
- Dependencies: consumes the common core via `uniphier_pinctrl_probe()` and `uniphier_pinctrl_pm_ops`; depends on local macros from `pinctrl-uniphier.h` to build `group`, `function`, and `pin` tables.
- Integration role: binds `compatible = "socionext,uniphier-ld11-pinctrl"` and supplies the SoC table the core uses for runtime register math, group enumeration, and GPIO request muxing.
- GPIO behavior: `uniphier_ld11_get_gpio_muxval()` reserves special mux values for XIRQ aliases (`13` for offsets 132/135, `14` for offsets 120-143, else `15`), so GPIO mode is not uniform across all ranges.
- Risks/study notes: the visible `spi1_*` group references pins `169-172`, but the visible pin table ends at pin `166`; if that is not resolved elsewhere, group/pin consistency would be a concrete risk. More generally, this file’s correctness depends on large hand-maintained parallel arrays staying aligned.
