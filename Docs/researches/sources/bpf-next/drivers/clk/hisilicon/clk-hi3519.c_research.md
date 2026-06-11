# Research: sources/bpf-next/drivers/clk/hisilicon/clk-hi3519.c

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/clk-hi3519.c`
Purpose: compact Hi3519 CRG clock driver exposing a small set of fixed-rate clocks, one FMC mux, several gates, and reset-controller integration.

Important symbols/configuration: internal IDs `HI3519_FIXED_*`, `HI3519_FMC_MUX`, `HI3519_NR_CLKS`; `hi3519_fixed_rate_clks`, `hi3519_mux_clks`, `hi3519_gate_clks`; `hi3519_clk_register()/unregister()`, `hi3519_clk_probe()/remove()`, OF match `"hisilicon,hi3519-crg"`.

Dependencies: HiSilicon common helpers from `clk.h`, reset helper `hisi_reset_init()/exit()`, dt-binding IDs.

Integration role: allocates a `hisi_clock_data`, registers fixed-rate/mux/gate clocks, publishes an OF onecell provider, and couples a reset controller with the same device.

Risks: fixed-rate frequencies and register bit positions are entirely table-driven with no validation; unwind labels are slightly non-idiomatic but functional. Failure to register reset support aborts probe even if clocks alone would work.

Study notes: this is one of the simplest HiSilicon drivers here and is mostly a standard user of the shared hisi clock library.
