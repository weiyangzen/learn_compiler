# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/iccsense.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/iccsense.c`
Purpose: parses current-sense (`ICCSENSE`) tables and expands them into per-rail resistor/config data. Important symbols: `nvbios_iccsense_table()` and `nvbios_iccsense_parse()`, which allocates `rail[]`, decodes version `0x10/0x20`, and inspects `extdev.type` to decide resistor count. Dependencies/integration: BIT `'P'`, extdev parser, kernel allocation; likely feeds power monitoring. Risks/study: parsing skips invalid extdev entries silently; memory ownership of allocated `rail[]` matters outside this file.
