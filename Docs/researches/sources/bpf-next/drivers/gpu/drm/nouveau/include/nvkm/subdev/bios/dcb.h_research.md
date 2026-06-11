# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/dcb.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/dcb.h`
DCB output table definitions. `struct dcb_output` is rich: output type, connector/bus/head masks, OR/link selection, and per-output unions for SOR/CRT/LVDS/TV/DP/TMDS details; helpers locate, parse, match, and iterate outputs. Integration role is the main display-output description layer. Risks are high because many downstream display decisions rely on these parsed fields.
