# Research: sources/bpf-next/drivers/media/pci/bt8xx/Kconfig

Source group: `group-002155-49d3cd7dca29`
Grouped report: `Docs/researches/groups/group-002155-49d3cd7dca29_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/Kconfig`
- Purpose: Kconfig entry point for Brooktree/Conexant Bt8xx media support.
- Important symbols/configuration: `VIDEO_BT848` builds the analog/video core `bttv`; `DVB_BT8XX` builds DVB/ATSC support on top of it and depends on `VIDEO_BT848`.
- Dependencies: `VIDEO_BT848` requires `PCI`, `I2C`, `VIDEO_DEV`, `RC_CORE`, `MEDIA_RADIO_SUPPORT`; selects analog helpers like `VIDEO_TUNER`, `VIDEO_TVEEPROM`, and vb2 SG DMA. `DVB_BT8XX` selects frontend/tuner helpers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.
- Integration role: establishes the build-time split between generic bttv analog support and bt878-based DVB transport support; `DVB_BT8XX` is not standalone.
- Risks: many `select` lines pull in legacy media subdrivers implicitly, so config changes can widen build surface; disabling `MEDIA_SUBDRV_AUTOSELECT` shifts more burden to manual dependency selection.
- Study notes: help text clarifies that DVB cards use the Bt8xx PCI bridge only for compressed MPEG transport and require software decoding.
