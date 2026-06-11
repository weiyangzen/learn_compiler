# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/fw.c

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/fw.c`
Generic falcon firmware object support. It patches signatures into images, maps firmware into a VMM when needed, loads/boots falcons, and parses two secure firmware container formats (`_hs` and `_hs_v2`) into loadable memory ranges and signature metadata. This is a critical ABI layer between raw firmware blobs and runtime loaders; risks are format-version branching, pointer arithmetic into blob headers, and strict assumptions about signature placement.
