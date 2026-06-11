# Research: sources/bpf-next/sound/soc/renesas/rcar/dma.c

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/dma.c`
- Purpose: unified DMA layer covering standard DMAEngine channels (`audmac`) and Audio-DMAC peri-peri (`audmac-pp`), including path discovery, address derivation, attach/start/stop, and pointer reporting.
- Important symbols/config: `struct rsnd_dma` models a transfer edge between `mod_from` and `mod_to`; `rsnd_dma_of_path()` infers whether a stream segment uses normal DMA or peri-peri based on pipeline position; `rsnd_gen2_dma_addr()` / `rsnd_gen4_dma_addr()` hardcode register-address mappings; `rsnd_dma_alloc()` chooses `rsnd_dmaen_ops` vs `rsnd_dmapp_ops`.
- Dependencies/integration/risks: uses OF DMA channels requested by source/SSI/SSIU/DVC modules and address info from `gen.c`; `core.c` and module probes call `rsnd_dma_attach()`. Risk areas: many generation-/busif-specific magic tables, incomplete support (`SSI9-4..7` warned unsupported, Gen4 limited to SSI0), and fallback to PIO when DMA attach fails.
