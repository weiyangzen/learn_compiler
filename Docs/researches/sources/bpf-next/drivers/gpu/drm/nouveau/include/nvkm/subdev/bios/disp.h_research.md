# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/disp.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/disp.h`
Display-script/table parser declarations. It covers a display table, output entries with up to three script indices, output configuration entries (`nvbios_ocfg`), and clock matching helpers. Integration role is wiring VBIOS display configuration and scripts to selected outputs/protocols. Study note: this is a key bridge from parsed DCB outputs to script-driven bringup.
