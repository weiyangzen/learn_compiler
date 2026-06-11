# Research: sources/bpf-next/drivers/media/pci/cobalt/m00460_evcnt_memmap_package.h

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/m00460_evcnt_memmap_package.h`
- Purpose: generated ABI for a simple event counter block.
- Important symbols: `struct m00460_evcnt_regmap`; enable and clear masks.
- Dependencies: used when starting/stopping DMA for input streams.
- Integration role: per-stream frame/event counting, likely for debug/synchronization.
- Study notes: output uses a different event counter in the syncgen block.
