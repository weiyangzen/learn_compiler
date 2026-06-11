# Research: sources/bpf-next/sound/pci/ymfpci/ymfpci.h

Source group: `group-004260-49cb49706735`
Grouped report: `Docs/researches/groups/group-004260-49cb49706735_research.md`

## `sources/bpf-next/sound/pci/ymfpci/ymfpci.h`
- Purpose: central register map and internal data model for the Yamaha DS-XG driver.
- Important symbols/configuration: the `YDSXGR_*` MMIO register map; legacy PCI config offsets `PCIR_DSXG_*`; DMA/control bank structs for playback/capture/effect; `struct snd_ymfpci_voice`, `struct snd_ymfpci_pcm`, and the main `struct snd_ymfpci`; saved-register index arrays for suspend/resume.
- Dependencies: ALSA PCM/rawmidi/AC97/timer APIs, optional gameport, Linux firmware and DMA infrastructure used by the implementation.
- Integration role: describes the double-buffered DSP control memory layout that `ymfpci_main.c` allocates and programs, and exposes creation/helper prototypes used by `ymfpci.c`.
- Risks: suspend/resume restore depends on `saved_regs_index[]` and `pci_saved_regs_index[]` staying aligned with what runtime code actually mutates; the main struct is large and stateful, with many fields updated from interrupt context.
- Study notes: the important conceptual pieces are the voice table, capture/effect bank arrays, PCM-side cached positions, and the split between MMIO registers and PCI legacy config registers.
