# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/gpio.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/gpio.h`
GPIO subdevice with event support. It depends on BIOS GPIO parsing, exposes reset/find/set/get helpers, and uses `nvkm_event` for edge/toggle notifications. Integration role is board-control lines and hotplug-like signaling. Risk is mapping logical BIOS GPIO tags to physical lines correctly.
