# Research: sources/bpf-next/include/linux/platform_data/microchip-ksz.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/microchip-ksz.h`
Purpose: platform-data contract for Microchip KSZ/LAN DSA switches. Key symbols: `enum ksz_chip_id` covering many switch IDs and `struct ksz_platform_data { struct dsa_chip_data cd; u32 chip_id; }`. Depends on `platform_data/dsa.h`; integration role is legacy switch registration where `cd` must be first for DSA helpers. Risks/study: first-member layout is explicitly relied on; wrong `chip_id` changes driver variant logic.
