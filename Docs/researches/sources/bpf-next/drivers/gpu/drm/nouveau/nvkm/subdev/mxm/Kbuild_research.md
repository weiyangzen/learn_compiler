# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/Kbuild

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/Kbuild`
- Purpose: build manifest for MXM support.
- Important symbols: `nvkm-y += ...` includes `base.o`, `mxms.o`, and `nv50.o`.
- Dependencies: Kbuild object aggregation only.
- Integration role: ensures MXM discovery/parsing and NV50-specific DCB sanitization are linked.
- Risks: no conditional compilation here; feature gating happens inside sources via ACPI/WMI `#if`s.
