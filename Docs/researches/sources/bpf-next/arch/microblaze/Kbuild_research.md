# Research: sources/bpf-next/arch/microblaze/Kbuild

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/Kbuild`
Purpose: top-level MicroBlaze arch subdir composition. It always includes `kernel/`, `mm/`, `boot/dts/`, adds `pci/` when `CONFIG_PCI`, and marks `boot` as a cleanable subdir. Integration role is purely build graph assembly.
