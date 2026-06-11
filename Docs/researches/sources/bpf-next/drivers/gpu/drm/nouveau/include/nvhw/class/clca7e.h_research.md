# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clca7e.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clca7e.h`
Companion `NVCA7E` image/window class for Blackwell display channels, with notifier control, size/storage, expanded format list, planar pitch, scaling/present control, ILUT, and explicit notifier/ISO/ILUT surface addresses. It integrates with `NVCA7D` for per-window image programming; key study points are new stereo-present fields and address-kind/target bits, with risk from plane/address misconfiguration and missing memory-layout flag compared with older `NVC57E`.
