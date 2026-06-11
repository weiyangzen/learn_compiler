# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/mcp77.c

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/mcp77.c`
Integrated-chipset backend that computes core/shader/vdec sources from fixed host clocks or two PLLs, then programs them after the GT215-style quiesce path. Symbols worth tracking are `calc_pll()`, `calc_P()`, `mcp77_clk_calc()`, and the source selectors `csrc/ssrc/vsrc`, plus post-dividers and coefficients stored in the object. Integration role is a generation-specific replacement for GT215 with different mast/divider register layout; risk is high because the source-selection logic is heuristic and only minimally validates unsupported combinations.
