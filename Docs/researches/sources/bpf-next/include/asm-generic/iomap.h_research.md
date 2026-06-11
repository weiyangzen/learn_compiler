# Research: sources/bpf-next/include/asm-generic/iomap.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/iomap.h`
- Purpose: declares generic iomap wrappers for opaque iomem cookies that may represent MMIO or PIO.
- Key symbols: `ioread*`, `iowrite*`, endian variants, 64-bit split-order helpers, `_rep` bulk accessors, `ioport_map`, `ioremap_np` fallback.
- Dependencies/integration: included from `<asm/io.h>` when `CONFIG_GENERIC_IOMAP`; implemented elsewhere.
- Risks/study notes: function declarations here define the integration contract; correctness depends on the opaque-cookie encoding strategy matching the implementation.
