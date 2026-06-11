# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_mmio.h

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mmio.h`
- Purpose: declaration layer for MMIO probe/setup and register access helpers.
- Important symbols/configuration: exports BAR probe functions, read/write/wait APIs, `xe_mmio_in_range()`, and inline `xe_mmio_adjusted_addr()` which applies `adj_offset` below `adj_limit`.
- Dependencies/integration/risks: small header, but `xe_mmio_adjusted_addr()` is the key policy hook for remapped register windows and is assumed by all accessors.
