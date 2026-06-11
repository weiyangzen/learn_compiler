# Research: sources/bpf-next/arch/powerpc/include/asm/mediabay.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/mediabay.h`
Simple media-bay API for older PowerBook-style systems. It defines media-bay content codes (`MB_FD`, `MB_CD`, `MB_PCI`, `MB_NO`) and, under `CONFIG_PMAC_MEDIABAY`, functions to query or temporarily lock media-bay callbacks for ATA initialization. Integration role is coordination between MacIO/media-bay hardware and drivers such as ATA. Risk/study note: without the config enabled everything degrades to stubs returning `MB_NO`, so feature detection must not rely only on API presence.
