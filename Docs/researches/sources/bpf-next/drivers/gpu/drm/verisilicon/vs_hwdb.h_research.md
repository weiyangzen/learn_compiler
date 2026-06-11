# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_hwdb.h

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_hwdb.h`
- Purpose: declares hardware capability tables and chip-identity structure.
- Important symbols: `struct vs_formats`, `struct vs_chip_identity`, `vs_fill_chip_identity()`.
- Integration role: bridges low-level identity probing and format exposure to planes/DRM.
- Risks/study notes: `formats` is a pointer to static tables, so capability mutation at runtime is not expected.
