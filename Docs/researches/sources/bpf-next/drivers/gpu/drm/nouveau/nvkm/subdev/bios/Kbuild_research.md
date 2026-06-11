# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/Kbuild

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/Kbuild`
Purpose: build manifest for the BIOS parsing/shadowing subsystem. Important configuration: appends all parser, table, and shadow-source objects into `nvkm-y`, including special tables like `M0203.o`/`P0260.o`. Integration role: defines which BIOS helpers are linked into Nouveau. Study note: the list is a good subsystem map; ordering is not logic-critical here but shows feature breadth.
