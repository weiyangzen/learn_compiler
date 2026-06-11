# Research: sources/bpf-next/drivers/clk/ingenic/jz4780-cgu.c

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/ingenic/jz4780-cgu.c`
- JZ4780 CGU definition with four PLLs (`APLL/MPLL/EPLL/VPLL`), custom OTG PHY rate/enable ops, a `core1` power-up clock, many high-level mux/div clocks (`CPU`, `DDR`, `VPU`, `LCD*`, `MSC*`, `UHC`, `GPU`, `HDMI`, `BCH`), and numerous gates.
- Integration is more complex than earlier Ingenic parts: descriptor tables plus custom `clk_ops` model nonstandard hardware control; main risks are the heavy reliance on sparse parent arrays, global `cgu` access from custom ops, and enable-only/power-sequencing behavior in `jz4780_core1_enable()` that acts more like CPU bring-up than a conventional clock gate.
