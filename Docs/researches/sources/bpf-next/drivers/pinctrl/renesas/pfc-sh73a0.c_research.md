# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-sh73a0.c

Source group: `group-003053-319ed7afc7de`
Grouped report: `Docs/researches/groups/group-003053-319ed7afc7de_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh73a0.c`
Purpose: full pinctrl/PFC description for SH73A0/R-Mobile, covering GPIO port metadata, mux selectors, named peripheral groups/functions, IRQ routing, bias handling, and a small embedded regulator used to switch SDHI/MMC VQMMC behavior.

Important symbols/configuration: `PORT_ALL(...)`/`CPU_ALL_PORT(...)` macros generate the dense port enum space (`PORT0`..`PORT309`); `pinmux_data[]` maps function marks to `PORTx_FNn` states and optional `MSEL2CR/MSEL3CR/MSEL4CR` selector bits; `SH73A0_PIN_*` macros define per-pin direction and pull capabilities in `pinmux_pins[]`; `pinmux_groups[]` and `pinmux_functions[]` are the newer pinctrl-facing grouping model; `pinmux_config_regs[]` lists every `PORTCR` register plus mux-selector control registers; `pinmux_irqs[]` binds GPIO-capable interrupt sources.

Dependencies/integration: heavily depends on `sh_pfc.h` metaprogramming/macros and on Linux regulator/pinctrl infrastructure (`regulator_desc`, `regulator_ops`, `rmobile_pinmux_get_bias`, `rmobile_pinmux_set_bias`). Integration is through `sh73a0_pinmux_info`, whose `.ops` adds SoC-specific init, bias access, and `pin_to_portcr` translation. `sh73a0_pinmux_soc_init()` registers `vccq_mc0` as a regulator supplying `vqmmc` for SDHI instances.

Risks: the file encodes many alternate locations for the same peripheral, often guarded by `MSEL*` bits, so invalid combinations are easy to create if tables drift. The regulator code assumes `pfc->windows[1].virt + 4` is the correct MSEL register window and uses raw bit 28, so window ordering is an implicit contract. Group/function naming is broad but duplicated-function variants (`scifa5`, `scifb`, `msiof2`, `lcd2`, multiple `i2c2/i2c3` routes) make conflict analysis nontrivial. Because most definitions are macro-generated, debugging usually requires expanding macro intent mentally rather than reading literal declarations.

Study notes: this file is best understood in four passes: `enum`/marks, `pinmux_data[]` mux rules, `pinmux_groups[]`/`pinmux_functions[]` peripheral composition, then `pinmux_config_regs[]`/`pinmux_data_regs[]`/`pinmux_irqs[]` hardware binding. The embedded regulator and bias ops are the few imperative parts and are the main places with runtime behavior instead of static data.
