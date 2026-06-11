# Research: sources/bpf-next/drivers/comedi/drivers/mite.h

Source group: `group-001205-6c7c55629332`
Grouped report: `Docs/researches/groups/group-001205-6c7c55629332_research.md`

## `sources/bpf-next/drivers/comedi/drivers/mite.h`
Public header for the MITE helper, defining `struct mite`, `mite_channel`, `mite_ring`, DMA descriptor layout, exported helper prototypes, and a few register constants needed by consumers. Its integration role is to let other Comedi drivers allocate rings, request DMA channels, and map device windows without duplicating MITE internals. Study notes: the header intentionally exposes only the small stable surface while hiding most register details in `mite.c`; consumers still depend on the async-buffer contract implied by the ring helpers.
