# Research: sources/bpf-next/drivers/clk/berlin/bg2.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/berlin/bg2.c`
- Purpose: full clock tree registration for Marvell Berlin2/BG2/BG2CD global clocks.
- Important symbols/configuration: register offsets, local clock-name enum/string table, `bg2_pll_map`, divider descriptors `bg2_divs`, gate descriptors `bg2_gates`, and `berlin2_clock_setup()` registered with `CLK_OF_DECLARE`.
- Dependencies: Berlin common primitives (`berlin2-avpll`, `berlin2-div`, `berlin2-pll`, `common.h`), DT bindings from `<dt-bindings/clock/berlin2.h>`, MMIO/CCF/OF APIs.
- Integration role: instantiates PLLs, AVPLL VCO/channels, bypass muxes, higher-level muxes, divider cells, gate cells, and a fixed-factor `twd` clock, then exposes them as a onecell provider.
- Risks: some clock relationships are explicitly incomplete/assumed in comments (`audio_fast_pll`, `video0_pll`, etc.); error handling mostly bails out with `iounmap()` but does not unregister partially created clocks; global mutable `clk_names[]` is rewritten based on DT-resolved parent names.
- Study notes: this is the Berlin2 composition file. The divider/gate tables are the key artifact; the executable code mostly loops over them to register the tree.
