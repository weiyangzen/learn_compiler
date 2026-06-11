# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-39x.c

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-39x.c`
- Purpose: SoC-specific MVEBU pinctrl description for Armada 39x, exposing MPP 0..59 mux options and GPIO ranges through the shared `pinctrl-mvebu` core.
- Important symbols: variant bitmask enum (`V_88F6920`, `V_88F6925`, `V_88F6928`), `armada_39x_mpp_modes[]` declarative mux table, `armada_39x_mpp_controls[]` with one MMIO-backed control block, and two `MPP_GPIO_RANGE()` entries covering GPIOs 0..59.
- Dependencies/config: DT matches `marvell,mv88f6920-pinctrl`, `marvell,mv88f6925-pinctrl`, `marvell,mv88f6928-pinctrl`; uses `device_get_match_data()` to set `soc->variant`; final probe path is `mvebu_pinctrl_simple_mmio_probe()`.
- Integration role: thin adapter layer; all real pinctrl/pinmux behavior is delegated to `pinctrl-mvebu.c`, while this file supplies the pin/function catalog and variant gating via `MPP_VAR_FUNCTION()`.
- Risks: `armada_39x_pinctrl_info` is a single static mutable struct populated in probe, so multiple instances would share state; correctness depends on `nmodes = armada_39x_mpp_controls[0].npins` staying aligned with the declarative table length.
- Study notes: variant masks are attached per setting, not per pin; this is a good reference for how older MVEBU drivers model one-pin unnamed groups plus per-SoC function availability.
