# Research: sources/bpf-next/sound/hda/controllers/Makefile

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/controllers/Makefile`
Purpose: builds the controller-specific modules.

Important symbols/configuration:
- Object groupings: `snd-hda-intel-y := intel.o`, `snd-hda-tegra-y := tegra.o`, `snd-hda-cix-ipbloq-y := cix-ipbloq.o`, `snd-hda-acpi-y := acpi.o`.
- `subdir-ccflags-y += -I$(src)/../common` exposes shared local headers.
- `CFLAGS_intel.o := -I$(src)` is needed for local tracepoint include generation.

Dependencies:
- Kconfig symbols `CONFIG_SND_HDA_*`.

Integration role:
- Wires controller implementations into distinct kernel modules.

Risks:
- `intel.o` has a custom include path specifically for tracepoints; trace header generation is sensitive to include layout.

Study notes:
- This file is the manifest of which `.c` files produce controller modules; there is no multi-object decomposition besides the single-source modules.
