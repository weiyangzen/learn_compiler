# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crcc37d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crcc37d.c`
- Purpose: Volta-family CRC backend with larger notifier format and RG-vs-output CRC entry selection.
- Key details: `crcc37d_set_src()` programs `HEAD_SET_CRC_CONTROL` and DMA handle; `crcc37d_get_entry()` switches between `rg_crc` and `output_crc[0]`; `crcc37d_ctx_finished()` interprets more overflow sources than `907d`. Dependencies: `crcc37d.h` packed layout, `pushc37b`, `clc37d`. Study note: `CONTROLLING_CHANNEL` is encoded as `i * 4`, unlike later backends that use `CORE`.
