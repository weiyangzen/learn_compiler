# Research: sources/bpf-next/drivers/clk/clk-plldig.c

Source group: `group-001097-fa3acff996f8`
Grouped report: `Docs/researches/groups/group-001097-fa3acff996f8_research.md`

## `sources/bpf-next/drivers/clk/clk-plldig.c`
- Purpose: LS1028A display PLLDIG driver for pixel/display outputs, exposing a programmable divider on top of a fixed VCO.
- Key symbols/config: `PLLDIG_*` register/mask definitions, `plldig_init()` for initial MFD/fractional setup, `plldig_determine_rate()` / `plldig_set_rate()` for `RFDPHI1`, and DT property `fsl,vco-hz` for user-specified VCO frequency.
- Dependencies/integration/risks: platform/MMIO driver with one parent input and OF clock provider; lock polling uses `readl_poll_timeout_atomic()`; `plldig_recalc_rate()` checks `PLLDIG_SSCGBYP_ENABLE` in `PLLDV` even though the bit is defined from `PLLFM`, which is a visible point to audit.
