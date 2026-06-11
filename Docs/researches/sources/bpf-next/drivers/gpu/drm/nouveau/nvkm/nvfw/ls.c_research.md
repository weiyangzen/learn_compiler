# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/nvfw/ls.c

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/nvfw/ls.c`
Parser/dumper for LS firmware descriptors and secure-bootloader signature metadata. It extracts bootloader/app sizes, overlay counts, secure bootloader markers, and per-app offsets used later by ACR LSFW builders; risk is again header-version branching.
