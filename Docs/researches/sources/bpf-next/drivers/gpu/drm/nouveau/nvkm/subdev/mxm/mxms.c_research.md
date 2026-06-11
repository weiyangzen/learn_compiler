# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/mxms.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/mxms.c`
- Purpose: raw MXMS blob parsing and iteration helpers.
- Important symbols: `mxms_version/headerlen/structlen/checksum/valid`; `mxms_foreach()` walks variable-format descriptors by type/version; `mxms_output_device()` decodes output-device fields into `struct mxms_odev`.
- Dependencies: unaligned little-endian helpers, MXM private state, debug logging.
- Integration role: parser library consumed by MXM discovery and NV50 DCB sanitization.
- Risks: many field decodes use direct casts like `*(u16 *)&mxms_data()[6]` and `*(u32 *)mxms`, which assume permissive alignment on supported architectures; unsupported descriptor types abort iteration immediately.
