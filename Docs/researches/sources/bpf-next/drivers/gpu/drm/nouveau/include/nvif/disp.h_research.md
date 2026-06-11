# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/disp.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/disp.h`
Minimal display-object wrapper `nvif_disp` with masks for connectors, outputs, and heads plus ctor/dtor declarations. It depends on `object.h` and sits above connector/output/head child objects; study note is that its ABI state is just bitmasks, leaving most display semantics to other headers.
