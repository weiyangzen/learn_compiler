# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/Makefile

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/Makefile`
- Purpose: assembles LiquidIO core and PF/VF front-end modules.
- Important symbols: `liquidio-core.o` aggregation list, `liquidio.o` for PF/main driver pieces, and `liquidio_vf.o` for VF-specific frontend.
- Dependencies: `CONFIG_LIQUIDIO_CORE`, `CONFIG_LIQUIDIO`, and `CONFIG_LIQUIDIO_VF`.
- Integration role: shows layering: shared device/queue/mailbox logic in `liquidio-core`, PF network driver entrypoints in `liquidio`, VF entrypoint in `liquidio_vf`.
- Risks: coupling is broad inside `liquidio-core`; ABI changes in common structs affect many objects.
- Study notes: this file is the best quick map of major LiquidIO subsystems.
