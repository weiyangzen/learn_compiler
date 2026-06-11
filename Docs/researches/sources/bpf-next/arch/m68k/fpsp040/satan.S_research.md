# Research: sources/bpf-next/arch/m68k/fpsp040/satan.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/satan.S`
- Purpose: software implementation of `fatan`, including denormal and huge/small argument specializations.
- Important symbols: `satan`, `satand`, bound constants, coefficient tables `ATANA*`, `ATANB*`, `ATANC*`, large lookup table `ATANTBL`, scratch aliases `X`, `ATANF`.
- Dependencies: external `t_frcinx`, `t_extdnrm`; uses `fpsp.h` scratch slots as local storage and assumes `d1` carries saved FPCR.
- Integration role: reused directly by `sacos`/`sasin` and as a standalone operation. It combines table-driven argument reduction for medium inputs with dedicated polynomial regimes for tiny and huge inputs.
- Risks: heavy dependence on precomputed table layout and compact exponent/fraction indexing; some code paths overwrite `FP_SCR1/2`, so callers must honor the standard scratch contract.
- Study notes: the three regimes are clear: table method for `1/16 <= |x| < 16`, odd polynomial for small `x`, reciprocal-plus-`pi/2` reduction for large `x`.
