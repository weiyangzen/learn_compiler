# Research: sources/bpf-next/drivers/clk/berlin/berlin2-div.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/berlin/berlin2-div.c`
- Purpose: composite clock implementation for Berlin2 divider/mux/gate cells that combine parent selection, divider bypass, fixed div-by-3 path, and gate control.
- Important symbols/configuration: `struct berlin2_div`, `clk_div[]` lookup, CCF sub-ops for gate/mux/rate, `berlin2_div_recalc_rate()`, and `berlin2_div_register()` using `clk_hw_register_composite()`.
- Dependencies: `berlin2-div.h`, CCF composite clock framework, MMIO, optional shared spinlock.
- Integration role: common Berlin building block used by `bg2.c` and `bg2q.c` to instantiate many fabric/peripheral clocks from register maps.
- Risks: only recalc/mux/gate are implemented, so clocks are observational rather than fully programmable; parent index 0 is reserved for PLL bypass semantics; locking is optional and caller-provided, so concurrent access safety depends on registration site.
- Study notes: the big ASCII-art comment is the model. The register map abstraction in `berlin2-div.h` is what makes many different cells share this single implementation.
