# Research: sources/bpf-next/sound/hda/Makefile

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/hda/Makefile`
- Purpose: Kbuild aggregation for HD-audio subdirectories.
- Important symbols/configuration: Always builds `core/`; conditionally builds `common/`, `codecs/`, `controllers/` under `CONFIG_SND_HDA`; comment notes controllers must be linked last so codec drivers hook before PCI probe when built-in.
- Dependencies: Kbuild directory recursion.
- Integration role: Encodes link-order dependency important for built-in initialization behavior.
- Risks: Reordering could change probe/hook timing for built-in kernels.
- Study notes: This file documents a subtle build-time integration contract absent from Kconfig.
