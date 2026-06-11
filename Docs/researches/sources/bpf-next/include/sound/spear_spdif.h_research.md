# Research: sources/bpf-next/include/sound/spear_spdif.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/spear_spdif.h`
Purpose: SPEAr SPDIF platform-data contract. It provides DMA params plus callback hooks for DMA-channel filtering and peripheral reset; depends implicitly on DMA channel types. Study note: callback-driven platform data means probe behavior can vary significantly by board without changes in the core driver.
