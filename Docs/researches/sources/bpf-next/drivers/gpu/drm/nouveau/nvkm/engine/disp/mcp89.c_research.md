# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/mcp89.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/mcp89.c`
Same pattern as `mcp77.c`, but MCP89 adds a custom DP function table `mcp89_sor_dp` and enables HDA on SORs. The display-function table switches root/user classes to GT214 values and uses `gt215_*` HDMI/backlight/HDA helpers, reflecting a newer feature set layered on G94-style core display logic. Integration-wise this is a generation-assembly file, not an algorithmic one. Study note: the only materially new detail is lane order `{3,2,1,0}` and HDA-capable SOR allocation; if audio or DP routing misbehaves, this is where the per-chip choice is made.
