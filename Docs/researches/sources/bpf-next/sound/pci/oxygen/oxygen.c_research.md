# Research: sources/bpf-next/sound/pci/oxygen/oxygen.c

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/oxygen.c`
Card-driver front end for the generic/reference CMI8788/8787 family plus a few board variants. It matches PCI subsystem IDs to model enums, initializes board-specific DAC/ADC chips via SPI/GPIO, exposes ALSA controls like DAC rolloff and digital-source selection, and fills `struct oxygen_model` overrides on top of `model_generic`. Dependencies are the shared core (`oxygen.h`, `oxygen_lib.c`, `oxygen_pcm.c`, `oxygen_mixer.c`), board codec headers, and `model_xonar_dg` for DG/DGX delegation; main risks are model-specific GPIO sequencing, resume paths that only reinitialize some components, and implicit assumptions that per-board cached register state is authoritative.
