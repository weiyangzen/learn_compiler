# Research: sources/bpf-next/sound/pci/emu10k1/emu10k1_main.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/emu10k1/emu10k1_main.c`
- Main hardware-control implementation for EMU10K1/Audigy/E-MU variants. It initializes/shuts down voices and DSP state, handles special board families (ECARD, cardbus, E-MU 1010/Hana), manages firmware loading for E-MU FPGA devices, detects IOMMU quirks, allocates DMA/page-table resources, and creates the chip instance.
- Important symbols: `snd_emu10k1_init()`, `snd_emu10k1_audio_enable()`, `snd_emu10k1_done()`, ECARD helpers (`snd_emu10k1_ecard_*`), cardbus init, E-MU 1010 firmware/event helpers, `snd_emu10k1_detect_iommu()`, `snd_emu10k1_create()`, huge `emu_chip_details[]`, and PM save/restore helpers under `CONFIG_PM_SLEEP`.
- Dependencies: PCI/DMA APIs, firmware loader, many EMU submodules (`p16v.h`, `tina2.h`, `p17v.h`), FPGA helper functions, snd-util memory manager, and register I/O helpers.
- Integration role: this is the real backend behind `snd_emu10k1_create()` called from `emu10k1.c`; it centralizes hardware diversity and lifecycle management.
- Risks: very hardware-specific and stateful. The IOMMU workaround widens DMA allocations because hardware can DMA past nominal bounds, which is a strong hint of silicon errata. Firmware/event handling for E-MU dock devices is asynchronous and timing-sensitive (`msleep` warm-up delays, GPIO-triggered workqueue). The chip-details table is effectively a behavior matrix; wrong entry selection misconfigures the card.
- Study notes: read `snd_emu10k1_create()` first, then jump to the relevant special init path for the card type (`ecard`, `emu_model`, `ca_cardbus_chip`, or plain Audigy/Live).
