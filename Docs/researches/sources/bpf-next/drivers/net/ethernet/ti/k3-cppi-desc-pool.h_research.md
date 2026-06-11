# Research: sources/bpf-next/drivers/net/ethernet/ti/k3-cppi-desc-pool.h

Source group: `group-002669-a38e9c1c2673`
Grouped report: `Docs/researches/groups/group-002669-a38e9c1c2673_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/k3-cppi-desc-pool.h`
- Public API header for the CPPI5 descriptor pool helper.
- Important symbols: opaque `struct k3_cppi_desc_pool`, creation/destruction, alloc/free, DMA/CPU translation, capacity/query helpers, and descriptor-sideband info accessors.
- Dependencies: generic kernel `device.h` / `types.h`.
- Integration role: narrow exported interface used by other TI K3 drivers instead of exposing `gen_pool`/DMA details directly.
- Risks/study notes: the API exposes descriptor indices for `desc_info` but does not define a helper to derive indices from descriptor pointers, so callers need their own consistent indexing scheme.
