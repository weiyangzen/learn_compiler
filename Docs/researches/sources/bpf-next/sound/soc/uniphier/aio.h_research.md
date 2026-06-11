# Research: sources/bpf-next/sound/soc/uniphier/aio.h

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/uniphier/aio.h`
- Purpose: common UniPhier AIO public header defining enums, stream names/IDs, topology structs, runtime state structs, and cross-file function prototypes.
- Important symbols: `struct uniphier_aio_swmap` models the virtual selector topology; `struct uniphier_aio_spec` and `struct uniphier_aio_chip_spec` describe SoC static data; `struct uniphier_aio_sub` carries PCM/compress runtime state, DMA/ring-buffer counters, and pass-through/IEC61937 fields; `uniphier_priv()` maps CPU DAI IDs to `chip->aios[]`.
- Dependencies/integration: included by all UniPhier source files; ties SoC description files, DMA layer, and common control code together. Exposes required external ops and helper entry points.
- Risks: `struct uniphier_aio_sub` mixes PCM and compress state in one object, so callers must respect which fields are valid; many fields are shared with IRQ context and require `lock`.
- Study notes: the large comment on “SoftWare MAPping” is the key architectural note for the whole UniPhier driver family.
