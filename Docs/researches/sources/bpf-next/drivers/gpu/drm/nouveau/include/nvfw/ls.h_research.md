# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/ls.h

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/ls.h`
Defines low-security firmware descriptor layouts across several versions, including overlay tables and HSBL headers. Important fields are code/data offsets, overlay counts, compression flags, and secure bootloader presence in v2. Integration role is firmware metadata parsing for LS falcons; risk is large fixed overlay arrays (`64`) and version-specific semantic changes hidden behind similarly named fields.
