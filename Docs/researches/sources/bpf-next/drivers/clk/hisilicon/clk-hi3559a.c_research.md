# Research: sources/bpf-next/drivers/clk/hisilicon/clk-hi3559a.c

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/clk-hi3559a.c`
Purpose: Hi3559A/Hi3559AV100 CRG and SHUB clock driver, including custom PLL clocks, large fixed-rate tables, mux/gate/divider registration, reset support, and two distinct compatible blocks.

Important symbols/configuration: custom PLL structs `hi3559av100_pll_clock` and `hi3559av100_clk_pll`, fixed-rate arrays for CRG and SHUB, mux/gate/divider tables, custom PLL ops `clk_pll_set_rate()/recalc_rate()`, SHUB default programming via `hi3559av100_shub_default_clk_set()`, per-compatible function tables `hi3559av100_crg_funcs` / `hi3559av100_shub_crg_funcs`, and driver probe/remove.

Dependencies: HiSilicon common clock helpers, reset helper, OF matches, low-level MMIO for direct default register programming, dt-binding IDs.

Integration role: serves two device variants from one driver: the main CRG block and the SHUB block. The CRG path mixes shared helper-registered clocks with custom PLL registration; SHUB uses fixed-rate/mux/divider/gate helpers and publishes its own provider.

Risks: `HI3559AV100_FIXED_148p5M` is initialized to `1485000000`, which looks like 1.485 GHz rather than 148.5 MHz; `mmc_clk_determine_rate()`-style correctness isn’t present here, so custom PLL math must be trusted; direct `ioremap()` in SHUB default setup ignores failure handling and writes hard-coded defaults outside normal regmap/devm patterns. Custom PLL registration does not unregister custom PLL clocks during cleanup.

Study notes: this file is less purely declarative than `clk-hi3519.c`; the custom PLL implementation and SHUB register pokes are the main logic to inspect.
