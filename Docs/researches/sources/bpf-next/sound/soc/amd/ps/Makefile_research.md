# Research: sources/bpf-next/sound/soc/amd/ps/Makefile

Source group: `group-004264-9f94a55703a0`
Grouped report: `Docs/researches/groups/group-004264-9f94a55703a0_research.md`

## `sources/bpf-next/sound/soc/amd/ps/Makefile`
Purpose: Kbuild fragment for the Pink Sardine (`ps`) AMD audio platform.

Important symbols/configuration:
- Composite objects: `snd-pci-ps-y := pci-ps.o ps-common.o`.
- Standalone objects: `snd-ps-pdm-dma-y := ps-pdm-dma.o`, `snd-ps-sdw-dma-y := ps-sdw-dma.o`, `snd-soc-ps-mach-y := ps-mach.o`.
- Build toggles:
  - `CONFIG_SND_SOC_AMD_PS` builds the PCI core, PDM DMA, and SoundWire DMA modules/objects.
  - `CONFIG_SND_SOC_AMD_PS_MACH` builds the machine driver object.

Dependencies and integration role:
- Encodes the compilation topology for this platform subdirectory.
- Shows the platform is split into PCI/common core plus separate DMA backends and an optional machine layer.

Risks:
- The object naming suggests loose coupling across several modules; symbol dependencies are not visible here, so config mismatches could surface only at link/load time.
- `ps-mach` is independently gated; enabling core support without machine support is likely valid but feature-limiting.

Study notes:
- This file is the quickest map of the subdirectory architecture.
- `pci-ps.o` + `ps-common.o` forms the main platform unit; PDM and SDW DMA support are built alongside it under the same config.
