# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/mcp77.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/mcp77.c`
Provides the MCP77 display-engine descriptor by composing mostly NV50/G94-era helpers into a chipset-specific `mcp77_disp` and a SOR vtable `mcp77_sor`. The only local logic is `mcp77_sor_new()`, which instantiates a non-HDA SOR, and `mcp77_disp_new()`, which hands the assembled ops table to `nvkm_disp_new_()`. Dependencies are the shared `chan`, `head`, and `ior` layers plus NVIF class constants; integration role is “bind known-good building blocks for this chipset.” Risk is low locally, but correctness depends entirely on the selected shared helpers matching MCP77 hardware assumptions.
