# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/volt.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/volt.h`
Voltage-control subdevice. `struct nvkm_volt` stores VID mapping, min/max uV, voltage-map ids, and board speedo; helpers query map values, current voltage, and set voltage by id/temperature/condition. Integration role is dynamic voltage selection paired with BIOS voltage/vmap tables. Risk is hardware safety and board-specific VID correctness.
