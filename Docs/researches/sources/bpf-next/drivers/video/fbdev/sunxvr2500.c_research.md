# Research: sources/bpf-next/drivers/video/fbdev/sunxvr2500.c

Source group: `group-003503-f5a93eada53f`
Grouped report: `Docs/researches/groups/group-003503-f5a93eada53f_research.md`

## `sources/bpf-next/drivers/video/fbdev/sunxvr2500.c`
- Purpose: simple PCI `fbdev` driver for Sun/3DLABS XVR-2500-class cards on sparc64, again mostly exposing firmware-established mode state.
- Important symbols/config: `struct s3d_info` tracks PCI device, OF node, mapped framebuffer, dimensions, and pseudo-palette; device IDs are enumerated in `s3d_pci_table`; `s3d_set_fbinfo()` establishes the fb layout.
- Dependencies: uses both PCI and OF, with geometry coming from OF properties and framebuffer aperture from PCI BAR 1; `aperture_remove_conflicting_pci_devices()` ensures ownership before enabling the card.
- Integration role: `s3d_pci_register()` enables the device, claims BAR 1, computes `line_length` from width/depth because OF `linebytes` is considered unreliable, maps VRAM, and registers the framebuffer.
- Risks: there is no remove callback in this file, so teardown/lifetime is incomplete in the visible code; no mode programming or DPMS exists, and pixel layout assumptions are fixed (`red@8`, `green@16`, `blue@24` in truecolor).
- Study notes: the comment about broken OF `linebytes` explains why stride is recomputed locally; `s3d_setcolreg()` only updates pseudo-palette entries 0..15 for truecolor console paths.
