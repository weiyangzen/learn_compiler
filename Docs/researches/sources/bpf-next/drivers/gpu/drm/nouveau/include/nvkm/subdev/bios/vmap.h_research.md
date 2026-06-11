# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/vmap.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/vmap.h`
Voltage-map parser definitions. `nvbios_vmap` holds three max ids; `nvbios_vmap_entry` maps mode/link to min/max and six signed args, implying curve definitions. Integration role is temperature/condition-dependent voltage ceiling mapping for `nvkm_volt`.
