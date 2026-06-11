# Research: sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus.h

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus.h`
Central Cedrus type header defining capability flags, per-codec run/control structs, per-buffer private storage, per-context state, codec op vtable, device struct, and many helper inlines for DMA addresses and reference-buffer lookup. It is the internal ABI across all Cedrus source files. Study notes: `cedrus_ctx.bit_depth` drives H.265 10-bit sizing, `cedrus_buffer` carries codec-private side buffers, and helper address math assumes single-plane vb2 DMA layout with plane offsets derived from format geometry.
