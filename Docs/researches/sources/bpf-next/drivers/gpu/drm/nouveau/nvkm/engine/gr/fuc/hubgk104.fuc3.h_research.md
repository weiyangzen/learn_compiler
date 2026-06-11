# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgk104.fuc3.h

Source group: `group-001742-50f959013076`
Grouped report: `Docs/researches/groups/group-001742-50f959013076_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgk104.fuc3.h`
- Purpose: embeds GK104 hub firmware with a much richer explicit context-switch state machine than the early GF100/GF117 hub blobs.
- Important symbols/config: beyond basic helpers, the code contains `init_gpc`, `chsw_prev_no_next`, `chsw_no_prev`, `ctx_4170s/w`, `ctx_redswitch`, `ctx_86c`, `ctx_mem`, `ctx_load`, `ctx_chan`, `ctx_mmio_exec`, `ctx_xfer`, and `ctx_xfer_no_post_mmio`; data layout keeps the same global arrays and counters.
- Dependencies: paired with GPC firmware and host-side channel/context programming; code/data offsets remain tightly coupled.
- Integration role: global Kepler hub controller that explicitly manages previous/next channel cases, GPC initialization, MMIO replay, and memory-backed context transfers.
- Risks and study notes: this is the first hub blob here where the higher-level policy is more visible than in raw GF100-era code; tracing the label flow from `main` into `ctx_load` and `ctx_xfer` is the fastest way to understand the runtime protocol.
