# Research: sources/bpf-next/drivers/media/pci/ivtv/Kconfig

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/Kconfig`
- Purpose: configuration menu for the legacy Conexant `ivtv` PCI capture stack, its ALSA sidecar, and framebuffer support.
- Key symbols/config: `VIDEO_IVTV` selects a large set of helper codecs/subdevices; `VIDEO_IVTV_ALSA` depends on `SND`; `VIDEO_FB_IVTV_FORCE_PAT` documents a PAT-related fallback where framebuffer memory becomes uncached.
- Dependencies/integration/risks: configuration makes the ivtv stack heavily dependent on ancillary media drivers; the help text is useful context for why `ivtv-alsa` exists separately from the main V4L2 PCM path.
