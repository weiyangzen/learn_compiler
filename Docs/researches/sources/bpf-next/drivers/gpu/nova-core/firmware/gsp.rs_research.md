# Research: sources/bpf-next/drivers/gpu/nova-core/firmware/gsp.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/firmware/gsp.rs`
- Purpose: loads the GSP ELF firmware, extracts the image/signature sections, DMA-maps them, and builds the 3-level radix page tables expected by the GSP bootloader.
- Important symbols: `GspFirmware` with mapped firmware SG tables `fw/level2/level1`, coherent `level0`, `signatures`, and `bootloader`; helper `map_into_lvl`.
- Dependencies: ELF section extractor, `RiscvFirmware`, `Chipset::arch()`, scatter-gather DMA mapping, GSP page size constants.
- Integration role: main firmware payload builder for later `GspFwWprMeta` creation and SEC2 booter consumption.
- Risks: section names are hardcoded by architecture/subfamily; missing or renamed ELF sections yield `EINVAL`. Page-table construction assumes 4 KiB GSP pages and linear mapping from SG segments.
- Study notes: the signature section choice is chipset-family-specific, especially TU11x versus TU10x and GA100 reusing Turing signatures.
