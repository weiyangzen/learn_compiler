# Research: sources/bpf-next/drivers/clk/bcm/clk-nsp.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-nsp.c`
- Purpose: NSP SoC clock descriptions for iProc arm PLL, GENPLL, and LCPLL0.
- Important symbols/configuration: `nsp_armpll_init()` delegates to `iproc_armpll_setup()`, while `genpll` and `lcpll0` use `iproc_pll_clk_setup()` with fractional NDIV and embedded power-control flags. Channel IDs come from `<dt-bindings/clock/bcm-nsp.h>`.
- Dependencies: `clk-iproc.h`, external `iproc_armpll_setup()` implementation, DT bindings, generic iProc PLL engine.
- Integration role: SoC metadata wrapper exposing compatible strings `brcm,nsp-armpll`, `brcm,nsp-genpll`, `brcm,nsp-lcpll0`.
- Risks: this file assumes the unseen ARMPLL helper handles its own registration and semantics; for the visible tables, correctness depends entirely on embedded-power and fractional-divider flag matching hardware.
- Study notes: compare with `clk-ns2.c` to see different iProc feature combinations: NSP uses `IPROC_CLK_PLL_HAS_NDIV_FRAC` and `IPROC_CLK_EMBED_PWRCTRL`, unlike NS2.
