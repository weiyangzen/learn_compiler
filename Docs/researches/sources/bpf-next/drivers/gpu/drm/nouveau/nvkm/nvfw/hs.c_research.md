# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/nvfw/hs.c

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/nvfw/hs.c`
Parser/dumper for HS firmware headers and load headers, including v2 metadata/signature layout. This is one of the key sources for understanding how `fw.c` derives load offsets, signature locations, and app ranges from packaged firmware.
