# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/pushc37b.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/pushc37b.h`
Minimal method-header adapter for `NVC37B` DMA packets. Only `PUSH_HDR()`, `PUSH_MTHD_HDR()`, and `PUSH_MTHD_INC` are defined, so this format appears to support straightforward incrementing method writes only in this header view. Dependency is `clc37b.h`; real behavior is intentionally thin and implementation-free here.
