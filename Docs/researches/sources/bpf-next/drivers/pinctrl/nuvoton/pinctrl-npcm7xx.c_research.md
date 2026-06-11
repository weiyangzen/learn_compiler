# Research: sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-npcm7xx.c

Source group: `group-003015-5fd9fcc69f93`
Grouped report: `Docs/researches/groups/group-003015-5fd9fcc69f93_research.md`

## `sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-npcm7xx.c`
Purpose: builtin Nuvoton NPCM7xx BMC pinctrl + GPIO + GPIO-IRQ driver, matched by `nuvoton,npcm750-pinctrl`. It wires per-bank GPIO MMIO with a syscon-backed GCR mux register block.

Important symbols/configuration: `struct npcm7xx_gpio`, `struct npcm7xx_pinctrl`, and the large `pincfg[]` table drive nearly everything. `NPCM7XX_GRPS`, `npcm7xx_groups[]`, `npcm7xx_funcs[]`, and `npcm7xx_pins[]` define the mux model; `NPCM7XX_PINCFG()` entries map each pin to up to 3 mux choices plus flags like `GPI`, `GPO`, `SLEW`, `SLEWLPC`, and encoded drive strengths via `DSTR()`.

Dependencies: Linux pinctrl, gpio-generic, irqchip, regmap/syscon, and firmware-node GPIO child parsing. Probe requires a syscon compatible lookup for `"nuvoton,npcm750-gcr"`, per-bank child nodes with `gpio-ranges`, MMIO resources, and IRQs.

Integration role: `npcm7xx_setfunc()` toggles GCR bits for selected functions; `npcm7xx_gpio_of()` instantiates generic GPIO chips and wraps their request/direction hooks through pinctrl helpers; `npcm7xx_gpio_register()` attaches a chained GPIO irqchip per bank; `npcm7xx_config_{get,set}` expose pulls, direction, open-drain/push-pull, debounce enable, slew, and drive strength.

Risks: the hand-maintained mux tables are large and easy to desynchronize. `npcm7xx_pinmux_set_mux()` passes `group` into `npcm7xx_setfunc()` instead of `function`; it works only because function/group enum ordering is intentionally mirrored here. `config_get()` treats `rc == 0` as failure, so valid “false/off” reads come back as `-EINVAL`. `pctrl->domain` is used in GPIO free paths but is not initialized in visible code.

Study notes: this file is mostly a data-driven SoC description wrapped around gpio-generic. The fastest way to understand behavior is to trace one pin through `pincfg[]`, `npcm7xx_pins[]`, and the relevant group/function arrays.
