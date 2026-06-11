# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/pllnv04.c

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/pllnv04.c`
Implements exhaustive single-stage and double-stage legacy PLL searches used across old clock/devinit paths. `getMNP_single()` and `getMNP_double()` encode many chip-version quirks, VCO/input constraints, and ad hoc limits, then `nv04_pll_calc()` selects the appropriate mode. This is core low-level math with many historical rules; study it alongside BIOS PLL descriptors because backend correctness depends on both.
