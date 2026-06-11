# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/top.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/top.h`
TOP subdevice definitions for hardware block topology discovery. `struct nvkm_top_device` maps subdev type/instance to addresses, fault ids, runlists, reset ids, and interrupt ids; helpers parse tables and translate between ids and subdevices. Integration role is dynamic hardware-topology lookup for newer chips. Risk is topology-table accuracy because many other subsystems depend on these mappings.
