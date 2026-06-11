# Research: sources/bpf-next/drivers/clk/hisilicon/clk.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/clk.c`
Purpose: shared HiSilicon clock registration library that maps MMIO resources, allocates `clk_onecell_data`, and wraps common clock registrations for fixed-rate, fixed-factor, mux, phase, divider, gate, separated gate, and Hi6220 custom divider types. `hisi_clk_lock` is the shared serialization primitive for MMIO clock ops.
Dependencies/integration: every HiSilicon driver in this subset consumes these helpers through `clk.h`. `hisi_clk_alloc()` is for platform-driver style probing; `hisi_clk_init()` is for pure OF init paths.
Risks/study notes: cleanup behavior is inconsistent by helper: some roll back on failure, `hisi_clk_register_phase()` returns immediately without unregistering prior successes, and `hisi_clk_register_gate_sep()`/`hi6220_clk_register_divider()` only log-and-continue. `hisi_clk_init()` uses unmanaged `of_iomap()`/`kzalloc()`, so lifetime is effectively “forever after boot.”
