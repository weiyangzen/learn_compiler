# Research: sources/bpf-next/crypto/async_tx/async_pq.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/async_tx/async_pq.c`
- Purpose: async-or-sync RAID6 P/Q syndrome generation and validation using DMA PQ engines when available.
- Important symbols: `async_gen_syndrome()` maps source/data pages, handles omitted P/Q destinations, and either submits `device_prep_dma_pq()` chains via `do_async_gen_syndrome()` or runs `raid6_call.gen_syndrome()` / `xor_syndrome()` synchronously; `async_syndrome_val()` validates existing P/Q against recomputed parity and can use `device_prep_dma_pq_val()`.
- Dependencies/integration: depends on RAID6 GF tables/callbacks, DMA PQ capabilities, and async_tx helpers; allocates a module-global `pq_scribble_page` at init for sync fallback when one parity output is omitted.
- Risks: many special cases exist around missing blocks, DMA max source counts, disable configs, and scratch-buffer requirements; the synchronous validation path mutates caller-visible block arrays temporarily and requires `submit->scribble`.
- Study notes: the macros `P(b,d)` and `Q(b,d)` are central: last two entries in the block array are always parity destinations/sources.
