# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usergf100.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usergf100.c`
GF100 DMA object implementation: extends `nvkm_dmaobj` with `flags0/flags5`, builds a 24-byte GPU object in `gf100_dmaobj_bind()`, and derives format bits from `gf100_dma_v0` or defaults when no extra args are provided. Important configuration axes are `kind`, `priv/user`, target encoding, and access encoding; the code also programs upper address bits into packed fields. Dependencies are the shared DMA ctor and GPU object helpers. Risks are in hardware-format bit packing and permissive defaulting when `size == 0`, which can mask caller omissions.
