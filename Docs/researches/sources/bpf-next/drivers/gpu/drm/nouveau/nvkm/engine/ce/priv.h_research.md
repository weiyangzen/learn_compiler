# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/priv.h

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/priv.h`
- Purpose: private CE-family declarations shared across CE implementation files.
- Important symbols/configuration: forward declarations for constructor helpers (`r535_ce_new`, `ga100_ce_*`), interrupt handlers (`gt215_ce_intr`, `gk104_ce_intr`, `gp100_ce_intr`), shared class object `gv100_ce_cclass`, and helper `gb202_ce_grce_mask()`.
- Dependencies/integration: includes the public `engine/ce.h`; acts as the local contract among CE sources.
- Risks/study notes: `r535_ce_new` is declared but not defined in the visible subset, so CE support extends beyond the files shown.
