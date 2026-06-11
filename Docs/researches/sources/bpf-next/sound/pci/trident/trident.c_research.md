# Research: sources/bpf-next/sound/pci/trident/trident.c

Source group: `group-004259-f23aa0e4316e`
Grouped report: `Docs/researches/groups/group-004259-f23aa0e4316e_research.md`

## `sources/bpf-next/sound/pci/trident/trident.c`
- Purpose: PCI probe/registration front-end for Trident 4DWave DX/NX and SiS 7018 cards.
- Important symbols/configuration: module params `pcm_channels` and `wavetable_size` feed directly into `snd_trident_create()`. `snd_trident_ids[]` matches DX, NX, and SiS7018 PCI IDs. `snd_trident_probe()` decides device naming, PCM device numbering, optional foldback/SPDIF devices, MIDI creation, and gameport setup.
- Dependencies: ALSA card allocation/registration, the exported Trident core functions declared in `trident.h`, PCI IDs from kernel headers, and PM ops `snd_trident_pm`.
- Integration role: thin orchestration layer. It does not touch hardware directly beyond passing the PCI device to `snd_trident_create()`. Feature exposure is device-variant dependent: foldback on DX/NX, SPDIF on NX/SI7018, MIDI only on non-SiS.
- Risks: feature matrix is encoded procedurally, so small condition mistakes change user-visible devices. The `pcm_spdif_device` argument to `snd_trident_create()` is derived from probe-time device enumeration and later reused by mixer/SPDIF control setup.
- Study notes: read this first for the high-level topology, then jump into `trident_main.c` for actual mechanics. The `((vendor << 16) | device)` pattern is the key discriminator used throughout the Trident codebase.
