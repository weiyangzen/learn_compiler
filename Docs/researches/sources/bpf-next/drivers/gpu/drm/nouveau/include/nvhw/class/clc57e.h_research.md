# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc57e.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc57e.h`
Describes the `NVC57E` window/overlay-like class methods for image size, storage layout, format selection, planar planes, scaling points, present control, color matrix coefficients, and ILUT setup. It is consumed by pushbuffer/method emitters, likely paired with `NVC57D` head/window control; study the supported pixel/YUV formats and note risks around planar indexing, packed-vs-planar confusion, and width/height field limits.
