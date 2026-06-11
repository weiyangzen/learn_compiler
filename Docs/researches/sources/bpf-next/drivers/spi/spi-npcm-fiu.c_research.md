# Research: sources/bpf-next/drivers/spi/spi-npcm-fiu.c

Source group: `group-003306-d7e451aa03ed`
Grouped report: `Docs/researches/groups/group-003306-d7e451aa03ed_research.md`

## `sources/bpf-next/drivers/spi/spi-npcm-fiu.c`

- Purpose: Nuvoton FIU SPI-MEM controller driver supporting UMA command mode and optional direct-mapped read/write windows.
- Important symbols/configuration: `struct npcm_fiu_info`/`struct fiu_data` define per-instance map size and CS count; `struct npcm_fiu_spi` caches direct-read config (`drd_op`), memory resource, regmap, clock, and `spix_mode`; `npcm_fiu_mem_ops` provides `exec_op` plus dirmap support.
- Dependencies: SPI-MEM, regmap-backed MMIO registers, optional syscon GCR fixup on NPCM7xx, clock API, reserved “memory” resource for direct mapping.
- Integration role: probe selects the FIU description by DT match plus alias ID, builds a regmap over the control window, enables the clock, and registers a SPI controller whose memory operations use either UMA register sequences or direct memory copies.
- Risks: generic `exec_op()` refuses `spix_mode` and addresses wider than 4 bytes; direct writes are effectively reserved for SPIX/direct-map workflows; `npcm_fiu_manualwrite()` keeps CS asserted across chunked UMA writes via `SW_CS`, so sequencing bugs would be costly; dirmap creation mutates global direct-read/direct-write controller state.
- Study notes: there are really two engines here: UMA for arbitrary small ops and direct mapping for bulk access. FIUX/SPIX mode changes the fast-path behavior materially.
