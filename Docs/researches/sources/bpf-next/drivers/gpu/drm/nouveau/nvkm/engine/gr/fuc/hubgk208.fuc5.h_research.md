# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgk208.fuc5.h

Source group: `group-001742-50f959013076`
Grouped report: `Docs/researches/groups/group-001742-50f959013076_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgk208.fuc5.h`
- Purpose: embeds GK208 hub firmware in `fuc5` format, carrying the GK104/GK110-style hub context machinery into a newer firmware ISA.
- Important symbols/config: data layout is unchanged at a high level; code still exposes recognizable routines such as `init_gpc`, `main`, `ih`, `ctx_4170s/w`, `ctx_redswitch`, `ctx_86c`, `ctx_mem`, `ctx_load`, `ctx_chan`, `ctx_mmio_exec`, and `ctx_xfer`.
- Dependencies: requires the matching fuc5 execution environment and coordination with the corresponding `gpcgk208.fuc5.h` firmware plus host-side context setup.
- Integration role: global hub controller for GK208-class GR context switching, with the same broad responsibilities as Kepler hub blobs but in a later microcode encoding.
- Risks and study notes: the raw instruction encoding changed substantially from fuc3, so reverse-engineering should be label-driven and ABI-driven; the useful comparison is against `hubgk104.fuc3.h`/`hubgk110.fuc3.h` at the routine level, not at the opcode level.
