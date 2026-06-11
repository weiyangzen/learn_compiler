# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_viu.h

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_viu.h`
Purpose: exposes VIU/OSD bit definitions and init/reset/AFBC control entry points. Important symbols: OSD block/color/interlace macros, AFBC path bits, and prototypes for reset and AFBC toggles. Dependencies/integration: consumed by plane/scanout code and `meson_viu.c`. Risks/study notes: these macros encode register layout assumptions directly; many callers will rely on the exact packing here rather than wrapping them in typed helpers.
