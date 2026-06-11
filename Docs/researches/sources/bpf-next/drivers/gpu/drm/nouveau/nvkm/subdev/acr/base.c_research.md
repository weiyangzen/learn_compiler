# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/base.c

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/base.c`
Core ACR orchestration. It tracks HS firmware blobs and managed LS falcons, builds or validates the WPR image, allocates WPR/VMM/instance memory, boots HS firmware, exposes falcon bootstrap services, and tears everything down on fini/dtor. This is the central integration layer tying together falcon firmware parsing, SEC2/PMU/GSP ownership, and WPR layout code; risks are large because ordering, ownership, and WPR address correctness all matter.
