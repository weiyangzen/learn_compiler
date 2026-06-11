# Research: sources/bpf-next/drivers/net/ethernet/emulex/Makefile

Source group: `group-002445-99b2d084d476`
Grouped report: `Docs/researches/groups/group-002445-99b2d084d476_research.md`

## `sources/bpf-next/drivers/net/ethernet/emulex/Makefile`
- Purpose: top-level build rule for Emulex Ethernet drivers.
- Important symbols/config:
  - `obj-$(CONFIG_BE2NET) += benet/`
- Dependencies: kernel kbuild; tied directly to `CONFIG_BE2NET`.
- Integration role: enters the `benet/` subdirectory only when the be2net driver is selected.
- Risks: none beyond standard kbuild gating.
- Study notes: confirms there is only one visible Emulex Ethernet subdriver in this subset.
