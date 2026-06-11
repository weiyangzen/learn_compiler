# Research: sources/bpf-next/drivers/clk/clk-sparx5.c

Source group: `group-001098-1da219323ddf`
Grouped report: `Docs/researches/groups/group-001098-1da219323ddf_research.md`

## `sources/bpf-next/drivers/clk/clk-sparx5.c`
- Purpose: platform clock driver for Microchip Sparx5 DPLLs, each represented as a programmable divider with optional fractional “rotation” correction.
- Important symbols/config:
  - `struct s5_pll_conf` holds `div`, `pre_div`, `rot_sel`, `rot_dir`, `rot_ena`, and computed `freq`.
  - `s5_calc_freq()` implements the hardware rate equation; `s5_search_fractional()` brute-forces fractional settings around a chosen divider.
  - `clk_names[]` names nine exported clocks (`core`, `ddr`, `cpu2`, etc.).
- Dependencies: MMIO, CCF, OF platform driver, `dt-bindings/clock/microchip,sparx5.h`.
- Integration role:
  - Registers one clock per 32-bit register in the mapped DPLL block.
  - OF provider uses a single integer index to select one of the named DPLLs.
- Risks:
  - In `s5_calc_params()`, the exact-divisible path sets `conf->div` but never sets `conf->freq`; that makes `determine_rate()` return `0` and `set_rate()` reject exact-divider requests with `-EOPNOTSUPP`.
  - `set_rate()` requires `eff_rate == rate`, so near matches from the fractional search are rejected instead of rounded.
  - No explicit validation prevents a divider value of zero from being programmed if upstream inputs are malformed.
- Study notes: the file is small and easy to reason about; the most important logic is in the fractional search and the exact-match bug around `conf->freq`.
