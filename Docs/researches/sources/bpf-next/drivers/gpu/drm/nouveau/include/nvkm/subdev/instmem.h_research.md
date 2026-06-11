# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/instmem.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/instmem.h`
Instance-memory subdevice. `struct nvkm_instmem` owns preserved/boot lists, reserved size, BAR2/PRAMIN mutex, and special memory objects like VBIOS, RAMHT, RAMRO, RAMFC; APIs create/wrap instance objects and read/write instance memory. Integration role is allocating GPU control structures stored in instance memory. Risks are suspend preservation and shared mapping synchronization.
