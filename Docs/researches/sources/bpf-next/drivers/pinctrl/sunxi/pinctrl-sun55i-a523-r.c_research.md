# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun55i-a523-r.c

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun55i-a523-r.c`
A523 R_PIO driver built from DT-derived bank metadata instead of a hard-coded per-pin function table.

Important symbols/configuration: `a523_r_nr_bank_pins` declares bank sizes for `PL` and `PM`; `a523_r_irq_bank_map[] = { 0, 1 }`; `a523_r_irq_bank_muxes` sets mux value `14` for both banks; `a523_r_pinctrl_data` sets `.irq_read_needs_mux = true`, `.io_bias_cfg_variant = BIAS_VOLTAGE_PIO_POW_MODE_SEL`, `.pin_base = PL_BASE`; probe calls `sunxi_pinctrl_dt_table_init(..., SUNXI_PINCTRL_NEW_REG_LAYOUT)`.

Dependencies/integration: depends on shared DT-table generation support in `pinctrl-sunxi-dt.o` instead of static `SUNXI_PIN(...)` arrays; matched by `"allwinner,sun55i-a523-r-pinctrl"`.

Risks: correctness now depends on DT-driven pin/function descriptions plus these compact bank metadata tables; mux value `14` is magic-number configuration and should stay aligned with core expectations; new-register-layout flag again changes register interpretation.

Study notes: this is the clearest example in the set of the newer data-driven approach, where the C file supplies only bank topology and controller quirks while DT provides the detailed pin inventory.
