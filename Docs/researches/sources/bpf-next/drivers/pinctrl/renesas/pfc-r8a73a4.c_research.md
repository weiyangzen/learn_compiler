# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a73a4.c

Source group: `group-003038-f620a790c957`
Grouped report: `Docs/researches/groups/group-003038-f620a790c957_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a73a4.c`
- Purpose: SoC-specific SH PFC description for Renesas `r8a73a4`; it encodes pin IDs, mux marks, mux-to-pin mappings, pin capabilities, peripheral pin groups, register layouts, and GPIO IRQ routing for the generic `sh_pfc` core.
- Important symbols/configuration: `CPU_ALL_PORT` expands the sparse port space (0-30, 32-40, 64-85, ... 320-329). The main `enum` defines data/input/output/function ranges plus `MSEL*CR_*` selector states and all `*_MARK` mux tokens. `pinmux_data[]` is the core truth table tying marks to `PORTx_FNn` plus optional `MSEL*CR` constraints.
- Pin capability model: `pinmux_pins[]` uses `R8A73A4_PIN_IO_PU_PD` and `R8A73A4_PIN_O` to declare per-pin GPIO direction and pull support; most pins are bidirectional with pull-up/down, but a few are output-only (`74`, `288`).
- Peripheral grouping/integration: static pin/mux arrays define groups for IRQC, MMCIF, SCIFA/B, and SDHI; `pinmux_groups[]`, `*_groups[]`, and `pinmux_functions[]` expose these to the shared pinctrl framework. Several peripherals have alternate placements (`scifb1_*` vs `scifb1_*_b`, same for `scifb2/3`), showing how board code or DT can choose routes.
- Register/binary-tooling relevance: `pinmux_config_regs[]` maps every `PORTCR()` register plus `MSEL1CR/3CR/4CR/5CR/8CR`; `pinmux_data_regs[]` maps DR registers by port bank; `pinmux_irqs[]` translates GPIO pins into IRQ lines. `r8a73a4_pin_to_portcr()` derives a `PORTCR` index from `pin >> 5` using `r8a73a4_portcr_offsets[]`, which is critical for bias operations through `rmobile_pinmux_get_bias/set_bias`.
- Dependencies: depends on `sh_pfc.h` macros/types (`PORT_*`, `PINMUX_DATA`, `SH_PFC_PIN_GROUP`, register descriptors, `sh_pfc_soc_info`) and shared Renesas helpers `rmobile_pinmux_get_bias` / `rmobile_pinmux_set_bias`.
- Risks: this file is heavily table-driven and manually synchronized; mistakes in a `*_MARK` entry, `MSEL*CR` condition, or bank/register address will silently misroute signals. Sparse/nonlinear pin numbering and duplicated alternate-function groups increase maintenance risk. Study `pinmux_data[]` together with `pinmux_config_regs[]` first; that pair explains most runtime behavior.
