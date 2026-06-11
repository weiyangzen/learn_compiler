# Research: sources/bpf-next/sound/pci/Makefile

Source group: `group-004233-f42b23efe6fd`
Grouped report: `Docs/researches/groups/group-004233-f42b23efe6fd_research.md`

## `sources/bpf-next/sound/pci/Makefile`
Purpose: Kbuild manifest for ALSA PCI drivers and shared PCI subdirectories.

Important symbols/configuration: per-driver object lists like `snd-ad1889-y := ad1889.o`, `obj-$(CONFIG_SND_AD1889) += snd-ad1889.o`, plus the aggregate `obj-$(CONFIG_SND) += ... ac97/ ...` list for driver subdirectories and shared code.

Dependencies/integration: this is the build bridge between `sound/pci/Kconfig` symbols and concrete objects. The `ac97/` subdir is built whenever sound is enabled, not only when a specific driver is selected.

Risks: because `ac97/` is under `obj-$(CONFIG_SND)`, buildability of the shared codec code matters broadly across PCI sound, not just AC97-specific drivers.

Study notes: useful for understanding link boundaries: some legacy drivers are single objects, while larger families live in subdirectories.
