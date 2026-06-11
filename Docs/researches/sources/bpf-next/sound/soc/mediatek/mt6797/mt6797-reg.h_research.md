# Research: sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-reg.h

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-reg.h`
Large MT6797 hardware register map and bitfield catalog. It defines the AFE MMIO ABI used by every MT6797 source file: memif registers, ADDA control blocks, IRQ control, PCM interface control, HD/align mode fields, and many shift/mask macros such as `DL1_MODE_SFT`, `IRQ1_MCU_ON_SFT`, and `PCM_FMT_SFT`. Integration role is foundational; the PCM, ADDA, and PCM-modem DAI code all construct register values from these definitions. Study note: because this header is extensive, tracking one feature is easiest by following a register family (`AFE_ADDA_*`, `PCM_*`, `AFE_IRQ_*`) rather than scanning linearly.
