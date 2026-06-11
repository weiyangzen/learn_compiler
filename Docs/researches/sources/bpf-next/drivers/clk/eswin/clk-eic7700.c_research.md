# Research: sources/bpf-next/drivers/clk/eswin/clk-eic7700.c

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/eswin/clk-eic7700.c`
Purpose: full ESWIN EIC7700 clock-controller description, including register offsets, fixed-rate PLL outputs, programmable PLLs, fixed factors, dividers, gates, muxes, and a CPU-PLL rate-change notifier workaround.

Important symbols/configuration: massive offset block for SYS-CRG registers; `EIC7700_NR_CLKS`; descriptor arrays `eic7700_fixed_rate_clks`, `eic7700_pll_clks`, `eic7700_factor_clks`, `eic7700_div_clks`, `eic7700_gate_clks`, `eic7700_early_clks`, `eic7700_mux_clks`, `eic7700_clks`; `eic7700_clk_pll_cpu_notifier_cb()`; `eic7700_clk_probe()` registration order; OF match `"eswin,eic7700-clock"`.

Dependencies: internal helper layer in `common.h`/`clk.c`, dt-bindings clock IDs, common clock framework, platform driver, notifier API.

Integration role: defines the actual EIC7700 tree and exposes it as an OF onecell provider. Registration order is deliberate: parents must exist before dependent mux/div/gate clocks, and the CPU PLL notifier protects runtime parent switching during CPU PLL changes.

Risks: heavy reliance on array indices as implicit references (`eic7700_fixed_rate_clks[7]`, `eic7700_early_clks[11]`, `eic7700_mux_clks[0]`) makes maintenance fragile; many fixed-rate clocks are hard-coded, including some zero-rate placeholders (`APLL_FOUT2/3`, `EXT_MCLK`); the notifier only handles PRE/POST change and assumes the bypass parent is valid. Static tree size and manual tables create high risk of ID/index mismatch.

Study notes: the file mixes two descriptor styles: raw `struct eswin_*_clock` arrays and generic `struct eswin_clk_info` typed arrays for later-stage dependent clocks. The CPU PLL notifier is the key non-declarative logic.
