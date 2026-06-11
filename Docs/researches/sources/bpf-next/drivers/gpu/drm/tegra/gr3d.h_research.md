# Research: sources/bpf-next/drivers/gpu/drm/tegra/gr3d.h

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/gr3d.h`
- Purpose: GR3D register-offset macros for address-bearing resources and the register-space bound.
- Important symbols: macros like `GR3D_IDX_ATTRIBUTE(x)`, `GR3D_TEX_TEX_ADDR(x)`, `GR3D_GLOBAL_SURFADDR(x)`, `GR3D_NUM_REGS`.
- Dependencies/integration: used to build the `addr_regs` bitmap in `gr3d.c`.
- Risks/study notes: these macros encode sparse high offsets up to `0xe88`; the large bitmap size in `gr3d.c` is directly driven by this header.
