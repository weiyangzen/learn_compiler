# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/priv.h

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/priv.h`
Purpose: private BIOS subsystem declarations. Important symbols/config: `struct nvbios_source` describes a BIOS shadow source with capability flags like `rw`, `ignore_checksum`, `no_pcir`, `require_checksum`; extern declarations enumerate all source backends. Integration role: shared contract between `shadow.c` and backend implementations. Study note: the flags explain shadow scoring behavior.
